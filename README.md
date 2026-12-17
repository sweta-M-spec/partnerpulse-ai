# PartnerPulse AI

An early prototype for AWS partner co-sell operations and opportunity quality review.

## Current capabilities

- Displays fictional sample opportunities.
- Calculates a transparent opportunity completeness score.
- Flags missing information and suggests next actions.
- Shows basic pipeline metrics.

## Important scope and safety notes

This starter version uses **synthetic data** and deterministic Python rules. It does not currently use Amazon Bedrock, Strands Agents, AWS Partner Central MCP, or Partner Central APIs. It does not create, submit, or update ACE opportunities.

Do not add real customer information, AWS credentials, access tokens, or confidential partner data to this repository.

## Run locally

Requires Python 3.10 or newer.

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
streamlit run app.py
```

Open the local URL printed by Streamlit, usually http://localhost:8501.

## Planned development

1. Improve opportunity validation and user experience.
2. Add an Amazon Bedrock-powered reasoning agent.
3. Add Strands Agents orchestration where appropriate.
4. Integrate AWS Partner Central MCP/API only after authorized access, eligibility, and API permissions are confirmed.
5. Add human approval before any write operation.
6. Deploy and record a working demo.

## Project status

Early prototype / starter scaffold. Features listed under Planned development are not implemented yet.
