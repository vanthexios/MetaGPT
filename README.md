> **Upstream Attribution:** Vanthex English Edition of [FoundationAgents/MetaGPT](https://github.com/FoundationAgents/MetaGPT), originally developed by its upstream authors and distributed under the **MIT** license. All original `LICENSE`, `NOTICE`, and copyright notices are preserved intact.

<p align="center">
  <a href="https://vanthex.io">
    <img src="./assets/vanthex-logo.png" alt="Vanthex Logo" width="220" />
  </a>
</p>

<h1 align="center">MetaGPT — Vanthex English Edition</h1>

<p align="center">
  Multi-agent framework that organizes LLM roles (PM, Architect, Engineer, QA) around Standard Operating Procedures.<br />
  <strong>Maintained English Distribution by <a href="https://vanthex.io">Vanthex Labs, Inc.</a></strong>
</p>

<p align="center">
  <a href="https://vanthex.io"><img src="https://img.shields.io/badge/Website-vanthex.io-111111?style=flat-square" alt="Website" /></a>
  <a href="https://vanthex.io/docs/"><img src="https://img.shields.io/badge/Docs-vanthex.io%2Fdocs-111111?style=flat-square" alt="Docs" /></a>
  <a href="https://github.com/vanthexios"><img src="https://img.shields.io/badge/GitHub-vanthexios-181717?style=flat-square&logo=github" alt="GitHub" /></a>
  <a href="https://x.com/vanthex"><img src="https://img.shields.io/badge/X-@vanthex-000000?style=flat-square&logo=x" alt="X" /></a>
  <a href="https://www.linkedin.com/company/vanthex/"><img src="https://img.shields.io/badge/LinkedIn-Vanthex-0A66C2?style=flat-square&logo=linkedin" alt="LinkedIn" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-2563EB?style=flat-square" alt="License" /></a>
</p>

---

## Overview

This framework models software engineering workflows as collaborating role-based agents. Given a single product requirement prompt, specialized agents produce user stories, design specs, API schemas, source code, and verification artifacts inside a local workspace.

## Key Capabilities

- **Role-Based Agents**: Dedicated Product Manager, Architect, Project Manager, Engineer, and QA roles.
- **SOP-Driven Pipelines**: Structured handoffs reduce hallucination across multi-step engineering tasks.
- **Multi-Provider LLM Config**: Works with OpenAI, Azure, Ollama, Groq, and OpenAI-compatible endpoints via `config2.yaml`.
- **Workspace Code Generation**: Outputs structured runnable project trees directly into `./workspace`.

## Quick Start

### Clone Repository

```bash
git clone https://github.com/vanthexios/MetaGPT.git
cd MetaGPT
```

### Installation & Setup

```bash
pip install --upgrade -e .

# Initialize default configuration at ~/.metagpt/config2.yaml
metagpt --init-config
```

### Basic Usage

Configure your API key and model in `~/.metagpt/config2.yaml`, then run:

```bash
metagpt "Create a CLI task tracker in Python"
```

## License

Distributed under the **MIT** license. See [`LICENSE`](./LICENSE) for full legal terms and preserved original copyright notices.

---

## Vanthex Official Links & Support

| Channel | Link |
| --- | --- |
| Website | [https://vanthex.io](https://vanthex.io) |
| Documentation | [https://vanthex.io/docs/](https://vanthex.io/docs/) |
| GitHub | [https://github.com/vanthexios](https://github.com/vanthexios) |
| X (Twitter) | [https://x.com/vanthex](https://x.com/vanthex) |
| LinkedIn | [https://www.linkedin.com/company/vanthex/](https://www.linkedin.com/company/vanthex/) |
| Community | [https://vanthex.io/community/](https://vanthex.io/community/) |
| System Status | [https://status.vanthex.io/](https://status.vanthex.io/) |
| Contact | [founder@vanthex.io](mailto:founder@vanthex.io) · [support@vanthex.io](mailto:support@vanthex.io) |
