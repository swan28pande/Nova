# Nova: Ragging the Local Way

A powerful document Q&A application that leverages RAG and local LLMs for comprehensive answers. Built with RAGLite for robust document processing and retrieval, and Streamlit for an intuitive chat interface, this system combines document-specific knowledge with local LLM capabilities to deliver accurate and contextual responses.



## Quick Start

For immediate testing, use these tested model configurations:
```bash
# LLM Model
bartowski/Llama-3.2-3B-Instruct-GGUF/Llama-3.2-3B-Instruct-Q4_K_M.gguf@4096

# Embedder Model
lm-kit/bge-m3-gguf/bge-m3-Q4_K_M.gguf@1024
```

## Features

- **Local LLM Integration**:
  - Uses llama-cpp-python models for local inference
  - Supports various quantization formats (Q4_K_M recommended)
  - Configurable context window sizes

- **Document Processing**:
  - PDF document upload and processing
  - Automatic text chunking and embedding
  - Hybrid search combining semantic and keyword matching
  - Reranking for better context selection

- **Multi-Model Integration**:
  - Local LLM for text generation (e.g., Llama-3.2-3B-Instruct)
  - Local embeddings using BGE models
  - FlashRank for local reranking

## Prerequisites

1. **Install spaCy Model**:
   ```bash
   pip install https://github.com/explosion/spacy-models/releases/download/xx_sent_ud_sm-3.7.0/xx_sent_ud_sm-3.7.0-py3-none-any.whl
   ```

2. **Install Accelerated llama-cpp-python** (Optional but recommended):
   ```bash
   # Configure installation variables
   LLAMA_CPP_PYTHON_VERSION=0.3.2
   PYTHON_VERSION=312 
   ACCELERATOR=metal  
   PLATFORM=macosx_11_0_arm64 


   # Install accelerated version
   pip install "https://github.com/abetlen/llama-cpp-python/releases/download/v$LLAMA_CPP_PYTHON_VERSION-$ACCELERATOR/llama_cpp_python-$LLAMA_CPP_PYTHON_VERSION-cp$PYTHON_VERSION-cp$PYTHON_VERSION-$PLATFORM.whl"
   ```


## Model Setup

RAGLite extends LiteLLM with support for llama.cpp models using llama-cpp-python. To select a llama.cpp model (e.g., from bartowski's collection), use a model identifier of the form "llama-cpp-python/<hugging_face_repo_id>/<filename>@<n_ctx>", where n_ctx is an optional parameter that specifies the context size of the model.
# Local RAG App — Simple Guide

A small, local document Q&A app. It uses local LLM models and hybrid search to answer questions about PDFs you upload.

Demo image:

![Demo image](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVR4nGNgYAAAAAMAAWgmWQ0AAAAASUVORK5CYII=)

Quick steps (very simple):

1. Install dependencies (in a virtualenv):

```bash
pip install -r requirements.txt
```

2. Set your model and DB (optional — defaults are used if not set):

```bash
export LLM_PATH="bartowski/Llama-3.2-3B-Instruct-GGUF/Llama-3.2-3B-Instruct-Q4_K_M.gguf@4096"
export EMBEDDER_PATH="lm-kit/bge-m3-gguf/bge-m3-Q4_K_M.gguf@1024"
export DB_URL="postgresql://user:pass@host/dbname?sslmode=require"
```

3. Run the app:

```bash
python -m streamlit run rag.py
```

4. Open your browser to the URL that Streamlit prints (usually http://localhost:8501).

Notes:
- The app uses local models via `llama-cpp-python`.
- If your DB URL includes `channel_binding`, the app will remove that param automatically to avoid driver errors.

