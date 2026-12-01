```bash
# Enter the fork from the repository root.
cd forks/graphrag

# Install workspace packages.
uv sync --all-packages --no-dev --python 3.12

# List API models.
curl http://127.0.0.1:8399/v1/models

# Test the chat model.
curl http://127.0.0.1:8399/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"gpt-6-luna","messages":[{"role":"user","content":"Reply with exactly OK."}]}'

# Initialize the test project.
LITELLM_LOCAL_MODEL_COST_MAP=True UV_CACHE_DIR=/private/tmp/graphrag-uv-cache uv run --no-sync --package graphrag --no-dev graphrag init \
  --root ./.tmp/test --model gpt-6-luna --embedding "Qwen3 Embedding 0.6B"

# Configure the local endpoint and add sample input.
.venv/bin/python - <<'PY'
from pathlib import Path
root = Path('.tmp/test')
settings = root / 'settings.yaml'
text = settings.read_text()
if '    api_base:' not in text:
    text = text.replace('    model_provider: openai\n', '    model_provider: openai\n    api_base: http://127.0.0.1:8399/v1\n')
if '  vector_size:' not in text:
    text = text.replace('vector_store:\n', 'vector_store:\n  vector_size: 1024\n')
settings.write_text(text)
(root / '.env').write_text('GRAPHRAG_API_KEY=local\n')
(root / 'input/example.txt').write_text('Victoria University of Wellington operates a digital twin project.\nAlice manages the digital twin project.\nBob develops the project data ingestion pipeline.\nThe pipeline imports building sensor readings into the digital twin.\nAlice works with Bob to monitor building energy consumption.\nThe Kelburn campus contains the buildings monitored by the project.\n')
PY

# Configure the embedding model in an existing test project.
.venv/bin/python - <<'PY'
from pathlib import Path
p = Path('.tmp/test/settings.yaml')
text = p.read_text().replace('UNCONFIGURED_EMBEDDING_MODEL', 'Qwen3 Embedding 0.6B')
if '  vector_size:' not in text:
    text = text.replace('vector_store:\n', 'vector_store:\n  vector_size: 1024\n')
p.write_text(text)
PY

# Check configuration without API validation or indexing.
LITELLM_LOCAL_MODEL_COST_MAP=True UV_CACHE_DIR=/private/tmp/graphrag-uv-cache uv run --no-sync --package graphrag --no-dev graphrag index --root ./.tmp/test --dry-run --skip-validation

# Build the knowledge graph and embeddings.
LITELLM_LOCAL_MODEL_COST_MAP=True UV_CACHE_DIR=/private/tmp/graphrag-uv-cache uv run --no-sync --package graphrag --no-dev graphrag index --root ./.tmp/test

# Query the indexed graph.
LITELLM_LOCAL_MODEL_COST_MAP=True UV_CACHE_DIR=/private/tmp/graphrag-uv-cache uv run --no-sync --package graphrag --no-dev graphrag query \
  --root ./.tmp/test --method local \
  "Who develops the data ingestion pipeline, and what does it import?"
```

```bash
# Initialize the AFC annual report project.
LITELLM_LOCAL_MODEL_COST_MAP=True UV_CACHE_DIR=/private/tmp/graphrag-uv-cache uv run --no-sync --package graphrag --no-dev graphrag init --root ./.tmp/afc_2025 --model gpt-6-luna --embedding "Qwen3 Embedding 0.6B"

# Configure the local API, Markdown input, and embedding dimensions.
.venv/bin/python - <<'PY'
from pathlib import Path
root = Path(".tmp/afc_2025")
p = root / "settings.yaml"
s = p.read_text()
if "    api_base:" not in s:
    s = s.replace("    model_provider: openai\n", "    model_provider: openai\n    api_base: http://127.0.0.1:8399/v1\n")
if "  file_pattern:" not in s:
    s = s.replace("input:\n", 'input:\n  file_pattern: ".*[.]md"\n')
if "  vector_size:" not in s:
    s = s.replace("vector_store:\n", "vector_store:\n  vector_size: 1024\n")
p.write_text(s)
(root / ".env").write_text("GRAPHRAG_API_KEY=local\n")
PY

# Build the AFC knowledge graph.
LITELLM_LOCAL_MODEL_COST_MAP=True UV_CACHE_DIR=/private/tmp/graphrag-uv-cache uv run --no-sync --package graphrag --no-dev graphrag index --root ./.tmp/afc_2025
```

```bash
# Test financial results.
LITELLM_LOCAL_MODEL_COST_MAP=True UV_CACHE_DIR=/private/tmp/graphrag-uv-cache uv run --no-sync --package graphrag --no-dev graphrag query --root ./.tmp/afc_2025 --method local 'According to the report for the year ended 31 March 2025, what were AFC Group Holdings Limited'"'"'s operating revenue, net profit or loss, cash and cash equivalents, and net equity? Distinguish 2025 from 2024 and report amounts in NZD.' > ./.tmp/afc_2025/financial_results.txt

# Test related party relationships.
LITELLM_LOCAL_MODEL_COST_MAP=True UV_CACHE_DIR=/private/tmp/graphrag-uv-cache uv run --no-sync --package graphrag --no-dev graphrag query --root ./.tmp/afc_2025 --method local 'How are NZ Silveray Group Limited, Yang Xia, JFC Group Limited and Jianfeng Chen connected to AFC Group Holdings Limited? What was the NZ Silveray related-party advance balance at 31 March 2025?' > ./.tmp/afc_2025/related_party_relationships.txt

# Test going concern.
LITELLM_LOCAL_MODEL_COST_MAP=True UV_CACHE_DIR=/private/tmp/graphrag-uv-cache uv run --no-sync --package graphrag --no-dev graphrag query --root ./.tmp/afc_2025 --method global 'Based only on the 2025 annual report, explain the main threats to AFC Group Holdings Limited'"'"'s ability to continue as a going concern and the support it depends on. What type of audit opinion did the auditor issue, and why?' > ./.tmp/afc_2025/going_concern.txt

```

```bash
# Compare financial figures using basic text retrieval.
LITELLM_LOCAL_MODEL_COST_MAP=True UV_CACHE_DIR=/private/tmp/graphrag-uv-cache uv run --no-sync --package graphrag --no-dev graphrag query --root ./.tmp/afc_2025 --method basic 'According to the report for the year ended 31 March 2025, what were AFC Group Holdings Limited'"'"'s operating revenue, net profit or loss, cash and cash equivalents, and net equity? Distinguish 2025 from 2024 and report amounts in NZD.' > ./.tmp/afc_2025/financial_results_basic.txt
```
