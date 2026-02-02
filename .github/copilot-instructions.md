```markdown
# Copilot Instructions for RAG Insurance Chatbot

## Tech Stack & Architecture

- **Language:** Python 3.8+ (recommended 3.11+)
- **Backend:** FastAPI (RESTful API)
- **AI/ML:** OpenAI GPT-3.5-turbo, Pinecone (vector DB), sentence-transformers for embeddings
- **Frontend:** Streamlit (demo interface)
- **Containerization:** Docker, docker-compose
- **Config:** `.env` for secrets and environment variables

## Key Directories & Files

- `src/` — Main source code
  - `main.py` — FastAPI entrypoint
  - `api/` — API routes and models
  - `processing/` — Document parsing, chunking, cleaning
  - `retrieval/` — Embedding, vector search, ranking
  - `generation/` — LLM interface, prompt templates, response generation
  - `config.py`, `models.py`, `exceptions.py`, `utils.py` — Core utilities and config
- `tests/` — Unit and integration tests
- `data/` — Raw, processed, and test data
- `requirements.txt` — Python dependencies
- `Dockerfile`, `docker-compose.yml` — Container setup
- `.env.example` — Environment variable template
- `README.md` — Project overview and quickstart

## Build & Test Commands

- **Install dependencies:**  
  `pip install -r requirements.txt`
- **Run API server (dev):**  
  `uvicorn src.main:app --reload`
- **Run Streamlit demo:**  
  `streamlit run streamlit_demo.py`
- **Run tests:**  
  `pytest`
- **Lint/format:**  
  `black src/`, `flake8 src/`, `mypy src/`
- **Docker (production):**  
  `docker-compose up --build`

## Project Conventions

- **Code style:** PEP8, snake_case for variables/functions, PascalCase for classes, SCREAMING_SNAKE_CASE for constants
- **Config:** All secrets/keys in `.env` (never commit real secrets)
- **Error handling:** Use custom exceptions in `src/exceptions.py`
- **Logging:** Centralized in `src/logging_config.py`
- **Testing:** Place unit tests in `tests/unit/`, integration tests in `tests/integration/`
- **Pre-commit hooks:** Configured in `.pre-commit-config.yaml`

## Contribution & Development

- See `CONTRIBUTING.md` for guidelines
- Follow coding standards in `docs/architecture/coding-standards.md`
- Reference architecture and workflow in `docs/architecture/tech-stack.md` and `docs/guides/development-guide.md`
- Use Docker for consistent local development

## Quickstart

1. Copy `.env.example` to `.env` and fill in required keys.
2. Install dependencies and run tests.
3. Start the API server or Streamlit demo as needed.

---
For more details, see the `README.md` and documentation in `docs/`.
```