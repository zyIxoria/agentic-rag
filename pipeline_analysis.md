# Phân Tích & Đối Chiếu Pipeline Xây Dựng Kho Tri Thức Pháp Luật V2.1

Tài liệu này tổng hợp kết quả kiểm tra trực tiếp source code của dự án và đối chiếu từng bước trong hình minh họa (`knowledge_pipeline.svg`, `knowledge_pipeline.png`) với triển khai thực tế trong hệ thống. Mọi thông số, tên mô hình, trường metadata và số liệu thống kê đều được xác minh trực tiếp từ mã nguồn và cơ sở dữ liệu ChromaDB hiện hành.

---

## 1. Tổng quan số liệu đã xác minh (Không nhầm lẫn giữa Văn bản – Chunks – Vectors)

| Đơn vị dữ liệu | Số lượng thực tế | Nguồn xác minh |
| :--- | :---: | :--- |
| **Văn bản pháp luật đầu vào (Documents)** | **19 văn bản** | `KhoaLuan_Crawler/tvpl_crawler.py` (`TARGET_DOCS`), `Data_Processing/data_corpus_raw/` (`19` cặp `.txt` + `_meta.json`), `Data_Processing/output_v2/build_metadata.json` (`input.total_documents = 19`) |
| **Đoạn văn bản sau phân đoạn (Chunks)** | **2.117 chunks** | `Data_Processing/output_v2/build_metadata.json` (`output.total_chunks = 2117`, `unique_chunk_ids = 2117`, `collisions_count = 0`) |
| **Vector lưu trữ trên ChromaDB (Vectors)** | **2.117 vectors (768-d)** | Collection `legal_labor_vietnamese_bi_encoder` tại `data/chroma_db` (`count() = 2117`, ánh xạ **1 chunk : 1 vector**) |

---

## 2. Đối chiếu chi tiết từng bước trong Pipeline với Source Code

### Bước 1: Văn bản pháp luật đầu vào (Input)
- **Module / File liên quan**:
  - [tvpl_crawler.py](file:///d:/Filehoc/KLCN/agentic-rag/KhoaLuan_Crawler/tvpl_crawler.py): `TARGET_DOCS`, class `TVPLPlaywrightScraper` (`run()`, `_extract_meta()`).
  - Thư mục dữ liệu thô: `Data_Processing/data_corpus_raw/` (19 tệp `.txt` toàn văn và 19 tệp `_meta.json` thuộc tính văn bản).
  - [build_dataset_v2.py](file:///d:/Filehoc/KLCN/agentic-rag/Data_Processing/build_dataset_v2.py): `find_raw_corpus_dir()`, `build_legal_dataset_v2()`.
- **Triển khai thực tế**:
  - Thu thập **19 văn bản quy phạm pháp luật** tiếng Việt lĩnh vực Lao động & Bảo hiểm xã hội (gồm Bộ luật, Luật, Nghị định, Thông tư, Quyết định; tiêu biểu: `BLLD_2019` — Bộ luật Lao động 2019 số `45/2019/QH14`).
  - Văn bản mang cấu trúc lập pháp phân cấp đặc thù: **Chương → Mục → Điều → Khoản → Điểm** (và Phụ lục/Bảng biểu).

### Bước 2: Làm sạch & Chuẩn hóa dữ liệu (Cleaning & Normalization)
- **Module / File liên quan**:
  - [tvpl_crawler.py](file:///d:/Filehoc/KLCN/agentic-rag/KhoaLuan_Crawler/tvpl_crawler.py): `TVPLPlaywrightScraper._clean_text()` và logic làm sạch DOM trong `run()`.
  - [metadata_restorer.py](file:///d:/Filehoc/KLCN/agentic-rag/Data_Processing/metadata_restorer.py): class `DocumentMetadataRestorer` (`clean_document_number()`, `extract_document_type()`, `parse_and_validate_date()`, `restore_metadata()`).
  - [models_v2.py](file:///d:/Filehoc/KLCN/agentic-rag/Data_Processing/models_v2.py): `sanitize_null()`, `NULL_PLACEHOLDERS`, các Pydantic validator (`normalize_optional_metadata`, `validate_dates`, `normalize_legal_status`).
- **Triển khai thực tế**:
  - Loại bỏ nhiễu HTML (`script`, `style`, `iframe`, `header`, `footer`, `nav`, quảng cáo, comments).
  - Chuẩn hóa ký tự và khoảng trắng (`\xa0` → khoảng trắng, xóa `\ufeff`, `\r`, gộp tab/khoảng trắng dư).
  - Làm sạch số hiệu văn bản, chuẩn hóa định dạng ngày (`DD/MM/YYYY` / `YYYY-MM-DD`) và chuyển các giá trị placeholder (`"Chưa xác định"`, `"Đã biết"`, `"N/A"`, `"0"`) về `null` (không tự suy diễn metadata).

### Bước 3: Phân đoạn văn bản pháp lý (Legal-Aware Chunking V2)
- **Module / File liên quan**:
  - [hierarchy_parser.py](file:///d:/Filehoc/KLCN/agentic-rag/Data_Processing/hierarchy_parser.py): class `HierarchyParser` (`parse()`, `is_chapter_reference()`).
  - [article_parser.py](file:///d:/Filehoc/KLCN/agentic-rag/Data_Processing/article_parser.py): class `ArticleClausePointParser` (`parse_article_header()`, `parse_article_content()`).
  - [appendix_parser.py](file:///d:/Filehoc/KLCN/agentic-rag/Data_Processing/appendix_parser.py): class `AppendixParser` (`parse_appendix_lines()`).
  - [config_v2.py](file:///d:/Filehoc/KLCN/agentic-rag/Data_Processing/config_v2.py): `ChunkerConfigV2`, `DEFAULT_CHUNKER_CONFIG`.
  - [chunker_v2.py](file:///d:/Filehoc/KLCN/agentic-rag/Data_Processing/chunker_v2.py): class `LegalAwareChunkerV2` (`chunk_corpus()`, `chunk_document()`, `_chunk_article()`, `_chunk_appendix_unit()`), hàm `split_long_text_safe()`.
- **Triển khai thực tế**:
  - Bóc tách cấu trúc phân cấp **Chương → Mục → Điều → Khoản → Điểm** (có lọc tham chiếu/trích dẫn để tránh nhận nhầm tiêu đề và lọc nhiễu số tiền/ngày tháng).
  - Tham số kiểm soát kích thước (`ChunkerConfigV2`):
    - `min_chunk_tokens = 100`
    - `target_chunk_tokens = 350`
    - `max_chunk_tokens = 800`
    - `overlap_tokens = 40` (`token_multiplier = 1.3`)
  - Chiến lược chia:
    - Giữ trọn vẹn cả Điều nếu `≤ 350 tokens` (VD: `BLLD_2019_Điều1_0`, `BLLD_2019_Điều2_1`).
    - Điều dài `> 350 tokens` được tách theo **Khoản → Điểm**, giữ kèm tiêu đề Điều/lời dẫn Khoản và gom các Khoản/Điểm ngắn liền kề cùng Điều (VD: `BLLD_2019_Điều3_Khoản1_2` gom Khoản 1 đến Khoản 2; `BLLD_2019_Điều3_Khoản3_3` chứa Khoản 3).
    - Nếu vẫn vượt trần `800 tokens`, cắt an toàn tại ranh giới câu (`split_long_text_safe`) có `overlap = 40 tokens` và không cắt giữa số liệu pháp lý.
  - Kết quả (`build_metadata.json`): **2.117 chunks**, `min = 26`, `median = 201`, `avg = 242.75`, `max = 800 tokens` (`0` chunk vượt 800 tokens), **0 ID collisions**.

### Bước 4: Gán Metadata & Xác thực Schema (Metadata & Validation)
- **Module / File liên quan**:
  - [models_v2.py](file:///d:/Filehoc/KLCN/agentic-rag/Data_Processing/models_v2.py): Pydantic V2 model `LegalChunkV2` (`to_target_dict()`).
  - [schema_v2.py](file:///d:/Filehoc/KLCN/agentic-rag/Data_Processing/schema_v2.py): `validate_dataset()`, `export_dataset_v2()`, `export_dataset_v2_jsonl()`, `generate_chunk_id()`.
  - [build_vietnamese_vector_store.py](file:///d:/Filehoc/KLCN/agentic-rag/Data_Processing/build_vietnamese_vector_store.py): ánh xạ metadata khi nạp vào ChromaDB (dòng 78–93).
- **Các trường Metadata thực tế trong source code**:
  - **Dataset V2 (`LegalChunkV2.to_target_dict()` — 21 trường metadata/định danh + `content`)**:
    - *Định danh & Văn bản*: `chunk_id`, `document_id`, `document_number`, `document_title`, `document_type`
    - *Phân cấp pháp lý*: `chapter_number`, `chapter_title`, `section_number`, `section_title`, `article_number`, `article_title`, `clause_number`, `point_number`
    - *Hiệu lực & Thời gian*: `issue_date`, `effective_from`, `effective_to`, `legal_status`
    - *Truy vết nguồn gốc*: `source_url`, `parent_document`, `parent_article`, `chunk_index`
  - **Metadata lưu trực tiếp trong ChromaDB (`build_vietnamese_vector_store.py`)** gồm 12 trường:
    `chunk_id`, `document_id`, `document_title`, `article_number`, `article_title`, `issue_date`, `effective_from`, `effective_to`, `legal_status`, `source_url`, `parent_document`, `parent_article`.
  - Độ phủ metadata cốt lõi (`document_number`, `document_type`, `issue_date`, `effective_from`, `source_url`, `legal_status`): **100% (2.117/2.117 chunks)**.

### Bước 5: Chuyển đổi Vector Embedding
- **Module / File liên quan**:
  - [build_vietnamese_vector_store.py](file:///d:/Filehoc/KLCN/agentic-rag/Data_Processing/build_vietnamese_vector_store.py): khởi tạo `SentenceTransformerEmbeddingProvider` và chạy batch embedding.
  - [embeddings.py](file:///d:/Filehoc/KLCN/agentic-rag/RAG/embedding/embeddings.py): `BaseEmbeddingProvider`, `SentenceTransformerEmbeddingProvider`, `l2_normalize_batch()`.
  - [config.py](file:///d:/Filehoc/KLCN/agentic-rag/RAG/config.py): `EmbeddingConfig` (`EMBEDDING_MODEL`, `EMBEDDING_BATCH_SIZE`, `NORMALIZE_EMBEDDINGS`).
- **Triển khai thực tế**:
  - Mô hình: **`bkai-foundation-models/vietnamese-bi-encoder`** (BKAI Vietnamese Bi-Encoder, kiến trúc PhoBERT, tự động giới hạn `max_seq_length = 256`).
  - Số chiều vector: **768 chiều (`768-d`)**.
  - Xử lý theo lô: `batch_size = 64`.
  - Chuẩn hóa vector: **L2 Normalization** (`normalize_embeddings = True`, qua `l2_normalize_batch()`).
  - Kết quả: Chuyển đổi 2.117 chunks văn bản thành **2.117 vector thực 768 chiều** (có kiểm tra nhất quán số chiều `dimension`).

### Bước 6: Lưu trữ & Truy xuất trên ChromaDB
- **Module / File liên quan**:
  - [chroma_store.py](file:///d:/Filehoc/KLCN/agentic-rag/RAG/vector_store/chroma_store.py): class `PersistentChromaStore` (`create_collection()`, `load_collection()`, `upsert()`).
  - [build_vietnamese_vector_store.py](file:///d:/Filehoc/KLCN/agentic-rag/Data_Processing/build_vietnamese_vector_store.py): khởi tạo collection và gọi `store.upsert(..., batch_size=500, deduplicate_batch=True)`.
  - [dense_retriever.py](file:///d:/Filehoc/KLCN/agentic-rag/RAG/retriever/dense_retriever.py): class `DenseTopKRetriever` (`retrieve()`).
- **Triển khai thực tế**:
  - Lưu trữ bền vững trên đĩa (`chromadb.PersistentClient`) tại `data/chroma_db`.
  - Collection chính: **`legal_labor_vietnamese_bi_encoder`**, `dataset_version = "v2.1"`.
  - Lưu đồng thời: `ids` (`chunk_id`), `embeddings` (768-d), `documents` (`content`), `metadatas` (12 trường pháp lý).
  - Chỉ mục & độ đo khoảng cách: **HNSW Cosine** (`hnsw:space = "cosine"`).
  - Truy xuất ngữ nghĩa (`DenseTopKRetriever.retrieve()`): Mã hóa câu hỏi thành vector 768-d → Tìm kiếm Top-K gần nhất theo Cosine Similarity (`1 - Distance`) → Hỗ trợ lọc metadata và lọc hiệu lực thời gian (`as_of_date` / `temporal_filter`).

---

## 3. Kiểm tra tính trung thực trước khi xuất bản hình minh họa

- [x] Không thay đổi bất kỳ tệp source code nào của dự án.
- [x] Đúng tên mô hình: `bkai-foundation-models/vietnamese-bi-encoder` (BKAI Vietnamese Bi-Encoder).
- [x] Đúng số chiều vector: `768` chiều, chuẩn hóa L2.
- [x] Đúng cơ chế phân đoạn: `Chương → Mục → Điều → Khoản → Điểm` (`LegalAwareChunkerV2`, `100–350–800 tokens`, `overlap = 40`).
- [x] Đúng các trường metadata thực tế có trong `LegalChunkV2` và `build_vietnamese_vector_store.py`.
- [x] Phân biệt rõ: **19 văn bản** → **2.117 chunks** → **2.117 vectors (768-d)**.
- [x] Không thêm thuật toán, bước xử lý hoặc công nghệ không tồn tại trong mã nguồn.
