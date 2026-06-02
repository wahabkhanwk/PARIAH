<p align="center">
  <img src="assets/pariah-logo.svg" alt="PARIAH" width="460">
</p>

<h3 align="center">AI-Powered Open-Source Malware Analysis Sandbox</h3>
<p align="center"><em>Per-sample containment · AI-assisted analysis · STIX 2.1 / TAXII 2.1 CTI</em></p>

<p align="center">
  <img alt="license" src="https://img.shields.io/badge/license-MIT-22d3ee">
  <img alt="python" src="https://img.shields.io/badge/python-3.12-2563eb">
  <img alt="react" src="https://img.shields.io/badge/dashboard-React%2018%20%2B%20TS-0ea5a3">
  <img alt="cti" src="https://img.shields.io/badge/output-STIX%202.1%20%2F%20TAXII%202.1-ef4444">
</p>

---

**PARIAH** turns raw malware samples into actionable Cyber Threat Intelligence. Every sample is
detonated inside its **own hardened, ephemeral container**, analysed statically, dynamically and at
the network level, enriched against multiple threat-intel platforms, mapped to **MITRE ATT&CK**, and
published as **STIX 2.1 / TAXII 2.1**. PARIAH is **AI-assisted, not AI-only** — the analyst always
sees the full raw evidence and can draw their own conclusions.

## Architecture

<p align="center">
  <img src="malware-sandbox/docs/architecture/pariah-architecture-simple.png" alt="PARIAH architecture" width="620">
</p>

A submission enters through the API, where the sample type is detected and routed to the right
engine. A dispatcher launches a dedicated container; the normalised event stream flows through
analysis and enrichment; and a finished CTI product reaches the dashboard and downstream consumers.

## Key features

- **Per-sample container isolation** — one suitable, auto-destroyed container per sample; gVisor
  (runsc) for ELF; dropped capabilities, seccomp, no-new-privileges, resource limits.
- **Fake-net (simnet) containment** — captures C2 / DNS / HTTP beacons with no real internet egress.
- **AI-assisted analysis** — model-agnostic LiteLLM router (Anthropic · OpenAI · Ollama (air-gapped)
  · OpenRouter · **GitHub Copilot via OAuth device-flow**) for summary, family classification,
  MITRE reasoning and deobfuscation.
- **Automatic multi-layer deobfuscation** — PowerShell, JavaScript, VBA, Python, Base64/XOR, with a
  per-layer audit trail.
- **MITRE ATT&CK mapping** — techniques with confidence + linked evidence; Navigator layer export.
- **Threat-intel enrichment** — VirusTotal, MalwareBazaar, Shodan, AbuseIPDB, OTX, URLScan.
- **STIX 2.1 / TAXII 2.1** — full bundles with TLP markings, ready for SIEM, SOAR, MISP, OpenCTI.
- **Analyst-first dashboard** — live event stream, verdict, IOC table, ATT&CK heatmap, IOC graph,
  decompilation, a full raw-evidence panel, and report-JSON / STIX downloads.

## Sandbox engines

| Engine | Runtime | Focus |
|---|---|---|
| Windows PE / DLL | Wine | API hooking, injection, persistence |
| Linux ELF | gVisor + eBPF | Syscalls, botnets, anti-analysis |
| Python / `.pyc` | Tracer | Decompilation, dangerous calls |
| Android APK | Frida | Crypto/SMS/network hooks, permissions |
| Office macros | LibreOffice | VBA/XLM deobfuscation, child processes |
| PCAP | Zeek + Suricata | C2 beacons, DGA, JA4/JA3, file carving |

## Quickstart

```bash
cd malware-sandbox

# one command brings up dashboard + API + worker + redis + minio + neo4j
make up
#   Dashboard : http://localhost:5173
#   API docs  : http://localhost:8001/docs   (override with PARIAH_API_PORT)

# build the per-sample engine images (wine_pe, gvisor_elf, ...)
make engines

# optional: install the gVisor (runsc) runtime for ELF isolation
sudo make install-gvisor
```

Air-gapped? Point the AI router at a local **Ollama** model — no sample ever leaves the host.

## Tech stack

**Backend** Python 3.12 · FastAPI · Celery · Redis · PostgreSQL/TimescaleDB · MinIO · Neo4j
**Frontend** React 18 · TypeScript · Vite · Tailwind · D3 · Cytoscape
**Infra** Docker · gVisor · Kubernetes-ready

## Project layout

```
malware-sandbox/
├── core/         schema · sample detection · dispatcher · CTI pipeline
├── engines/      wine_pe · gvisor_elf · python_trace · avd_apk · libreoffice_macro · zeek_pcap
├── analysis/     ai_engine · ioc_extractor · mitre_mapper · deobfuscator
├── enrichment/   virustotal · malwarebazaar · shodan · abuseipdb · otx_urlscan
├── output/       stix_builder · taxii_server · report_generator
├── api/          FastAPI REST + WebSocket
├── dashboard/    React + TypeScript SPA
└── docs/         architecture, deployment, schema
```

## CTI lifecycle

Planning & Direction → **Collection** (detonate + enrich) → **Processing** (normalise) →
**Analysis** (AI · MITRE · attribution) → **Dissemination** (STIX bundle · TAXII · webhooks).

## Project

Built for the **Cyber Threat Intelligence** course at **Air University**.

- **Team:** Abdul Wahab Khan · Talha Bilal · Muhammad Fazeel
- **Instructor:** Mam Laraib

## Disclaimer

PARIAH executes live malware. Run it only in an isolated, authorised environment. The maintainers
accept no liability for misuse. For defensive research, CTI and education.

## License

[MIT](LICENSE)
