# AWS Cloud Cost & FinOps Management Platform

Enterprise Cloud Financial Governance, Multi-Account Cost Allocation & Optimization Platform built with Next.js, TypeScript, Tailwind CSS, Python FastAPI, and PostgreSQL.

---

## Quick Start (Docker Compose)

```bash
# 1. Clone repository & navigate to directory
cd Finops1

# 2. Copy environment file
cp docker/.env.example .env

# 3. Spin up full stack (Frontend, Backend, Postgres, Redis)
docker-compose up -d
```

---

## Local Development Execution

### Backend (Python FastAPI)
```bash
cd backend
pip install -r requirements.txt
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```
API Documentation: [http://localhost:8000/docs](http://localhost:8000/docs)

### Frontend (Next.js 14)
```bash
cd frontend
npm install
npm run dev
```
Web Application: [http://localhost:3000](http://localhost:3000)

---

## Testing

Run Pytest suite:
```bash
pytest tests/
```

---

## Key Features & Business Formulas
- **5 Allocation Methods**: Direct Tag, Equal, Weighted %, Resource Based (CPU/RAM/Storage), Hybrid
- **True Application Cloud Cost**:
  $$\text{True Cost} = \text{Direct Cost} + \text{Shared Cost} + \text{Landing Zone Cost} + \text{Security Cost} + \text{Network Cost} + \text{Monitoring Cost}$$
- **USD & VND Multi-Currency**: Configurable period exchange rate ($48,500 ≈ 1.25B VNĐ)
- **Executive AI Insight Engine**: Grounded Key Findings and Recommendations based on real database metrics
- **10-Sheet Excel & Executive PDF Generator**
