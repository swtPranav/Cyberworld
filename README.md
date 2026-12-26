# CyberWorld

CyberWorld is a predictive cyber-defense platform for forecasting how a network attack may progress. Instead of only identifying suspicious traffic after an event occurs, it models the sequence of network states and estimates the attacker’s next likely stage.

The project combines a React SOC dashboard, a FastAPI model service, deterministic demo data, MITRE ATT&CK mappings, explainability views, and a Python-based forecasting pipeline.

## What it provides

- Live network telemetry monitoring with playback controls
- Multi-step attack trajectory forecasting
- MITRE ATT&CK stage mapping and threat scoring
- Incident investigation and case-management views
- Explainability, benchmark, and model-training screens
- CSV telemetry ingestion and feature engineering
- FastAPI endpoints for health checks, forecasting, and enrichment
- An offline-first TypeScript simulator for running the dashboard without the backend

## Architecture

```text
CSV / NetFlow / PCAP telemetry
              |
              v
Chronological feature engineering
              |
              v
World-model forecasting service (FastAPI)
              |
              +--> Attack-stage forecasts
              +--> Threat scores and recommendations
              +--> Explainability data
              |
              v
React SOC dashboard (Vite)
```

The dashboard uses its deterministic simulator by default, so it can be explored without a running model service. The backend can be enabled in `src/App.tsx` when API-backed inference is required.

## Requirements

- Node.js 18 or newer
- Python 3.10 or newer
- npm

## Run locally

Install the frontend dependencies:

```bash
npm install
```

Create a local environment file if you want to use Gemini-powered features:

```bash
copy .env.example .env.local       # Windows
cp .env.example .env.local         # macOS/Linux
```

Add your own `VITE_GEMINI_API_KEY` to `.env.local`. This file is ignored by Git and must never be committed.

Start the dashboard:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Start the FastAPI service

In a second terminal, from the repository root:

```bash
python -m pip install -r cyberworld/requirements.txt
python -m uvicorn cyberworld.backend.api:app --host 127.0.0.1 --port 8000 --reload
```

Verify the service:

```bash
curl http://127.0.0.1:8000/api/health
```

## Development commands

```bash
npm run lint       # TypeScript type checking
npm run build      # Production frontend build
python -m pytest cyberworld/tests/test_suite.py -q
```

Generate sample telemetry or train a model:

```bash
python cyberworld/data/generate_sample.py --output artifacts/sample_traffic.csv
python cyberworld/training/train.py --data artifacts/sample_traffic.csv --epochs 10
```

## Repository layout

```text
src/                       React dashboard and client-side simulator
cyberworld/backend/        FastAPI service and ingestion endpoints
cyberworld/data/           Synthetic data and feature engineering
cyberworld/models/         Forecasting and explainability code
cyberworld/cybersecurity/  MITRE mappings, scoring, and recommendations
cyberworld/tests/          Automated Python test suite
cyberworld/training/       Chronological model-training pipeline
artifacts/                 Sample telemetry and model configuration
```

## Security and data handling

CyberWorld is intended for defensive research and SOC workflow prototyping. Use sanitized or synthetic telemetry when sharing the project. Do not commit API keys, credentials, production packet captures, or sensitive network records. Local secrets in `.env.local` are excluded by `.gitignore`.

## Status

The current implementation is a working prototype with a SOC dashboard, deterministic offline simulation, and a FastAPI backend suitable for local experimentation and further model integration.
