# Rob Wingfield

**Advanced AI Systems & Security Architect · Full-Stack Engineer · Founder, TRW Labs Inc. · 30+ Yrs Aerospace & Flight Test · USAF Veteran**

[robwingfield.com](https://robwingfield.com) · [LinkedIn](https://www.linkedin.com/in/therobwingfield) · [X](https://x.com/therobwingfield) · [rob@trwlabs.com](mailto:rob@trwlabs.com)

---

**Flight-Test Discipline. Advanced AI Systems.**

Thirty years in aerospace and flight test taught me to ask what happens when conditions change. Today I build sovereign AI systems that check answers against authoritative records and stop actions that exceed an operator's approval.

*Open to Principal AI Systems, Security Architecture, and Special Projects leadership roles.*

### Engineering Rules

- **Code Over Prompts** — Permissions, tenant isolation, grounding checks, and financial arithmetic live in deterministic code and cryptography—never in prompt suggestions an LLM can drift past.
- **Stress-Test to Failure** — Concurrency races, log tampering, argument-swap attacks, and offline degradation are verified in automated adversarial harnesses before release.
- **Prototype the Hardest Part First** — Test the riskiest operational or security assumption early on real hardware and bring reproducible evidence to architecture review.
- **Sovereign by Default** — Systems run locally, self-hosted, or air-gapped with zero third-party telemetry unless explicitly authorized by the operator.

---

### Verified Open-Source Programs

| Program | What it is | Stack |
| :--- | :--- | :--- |
| **[aegis-ai-guard](https://github.com/therobwingfield/aegis-ai-guard)** | Zero-dependency Python 3.11+ AI security primitives: SHA-256/HMAC tamper-evident audit chains (SQLite immutability triggers), entity & attribute grounding verification, action-bound single-use HMAC tool-call guardrails, and BiDi/entropy output firewalls. **[v1.0.0 Release](https://github.com/therobwingfield/aegis-ai-guard/releases/tag/v1.0.0)** · **[CI Runs](https://github.com/therobwingfield/aegis-ai-guard/actions)** | Python 3.11+ · 0 Runtime Deps · PEP 561 Strict · SQLite WAL |
| **[Tally](https://github.com/therobwingfield/tally)** | Self-hosted, multi-household budgeting PWA with flex & zero-based budgets, integer-cents math, CI-verified PostgreSQL tenant isolation, native RFC 8291 Web Push, and an optional BYOK voice/text AI assistant whose arithmetic runs strictly in app code. **[v1.0.0 Release](https://github.com/therobwingfield/tally/releases/tag/v1.0.0)** | Next.js 15 · React 19 · TypeScript · PostgreSQL · Prisma |
| **[Halo](https://github.com/therobwingfield/Halo)** | Frameless Windows 11 screen dimmer with per-display content-adaptive glare detection (Auto-Dim), crash-safe EDID hardware brightness recovery over DDC/CI, and a minimalist floating clock. **[View Windows Release](https://github.com/therobwingfield/Halo/releases/latest)** | Electron · React · TypeScript · Python (DDC/CI) |

---

### Technical Briefs (Sanitized Production Systems)

*Most commercial, clinical, and operational production codebases live in private repositories. Architecture walkthroughs are available on request via [robwingfield.com](https://robwingfield.com).*

- **Field Operations — Offline-Capable Parts & Grounded Vision Platform:** Local SQLite FTS index across 64,000+ cross-referenced part identifiers for ruggedized terminals (including camera-less hardware), hardware-gated mobile OCR for printed & handwritten labels, code-enforced ID grounding, TOTP MFA, SHA-256 audit chains, and 274 automated pre-deploy security, concurrency, and race-condition tests.
- **Clinical AI — Encrypted Multi-Tenant Healthcare Platforms:** Clean-room clinical AI scribing & FHIR R4 systems with IndexedDB chunk-buffered browser audio capture until server confirmation, diarized transcription, explicit clinical *Flags for review*, AES-256-GCM field & media encryption at rest, scrypt auth, server-enforced RBAC, and Playwright E2E verification.
- **Sovereign & Hybrid AI Inference Infrastructure:** Clear separation between fully air-gapped local execution (`llama.cpp`, GGUF, LoRA, hybrid RAG, tiered semantic memory) and operator-approved hybrid endpoints with code-enforced tool scopes, per-user daily caps, WebRTC voice pipelines, and hardened Linux / Caddy zero-downtime release drills.

---

### Core Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Daily Production** | TypeScript, JavaScript, Python, SQL, PowerShell, Bash |
| **Systems & Range** | C, C++, Rust, Go, C#/.NET, Objective-C, Kotlin |
| **Web & Desktop** | Next.js, React, Astro, Vite, Electron, PWAs, Vanilla CSS / Tailwind |
| **Backend & Data** | Node.js, PostgreSQL, Prisma, Drizzle ORM, SQLite, Redis, FHIR R4 |
| **AI & Inference** | PyTorch, `llama.cpp`, vLLM, Open-Weight & Frontier Models, Hybrid RAG, Vision OCR, WebRTC Voice |
| **Security & Infra** | Linux VPS, Docker, Caddy, TLS/HSTS/CSP Hardening, AES-256-GCM, SHA-256/HMAC Audit Chains, NIST SP 800-53 / SOC 2 |

---

### Background, Training & Technical Papers

- **Founder & Principal Architect — TRW Labs Inc.:** Independent software and AI engineering lab building sovereign AI platforms, security-hardened full-stack software, encrypted clinical AI workflows, and open-source AI security primitives.
- **Aerospace & Flight-Test Leadership (30+ Years):** Business & corporate aviation, aerospace manufacturing, and defense flight-test operations—including avionics management, complex systems integration, and aerospace production leadership for teams up to 56 across Bombardier, Textron Aviation, Raytheon, and Northrop Grumman. **U.S. Air Force Veteran.**
- **Security & AI Training:** Anthropic · Generative AI · Ethical Hacking & Red Team Operations · Full-Stack Web Development.
- **Independent Technical Papers (Concept-Stage, Open-Source Analyses with `[E]/[C]/[S]/[D]` Evidence Tagging):**
  - [Thermodynamic & Orbital Foundations for Global Rapid-Response Hypersonic Transit Platforms (Rev 1.1 · 21 pp. · PDF)](https://robwingfield.com/assets/papers/Hypersonic_Transit_Platform_Rev1.1.pdf)
  - [The Stratospheric Defense Doctrine (Rev 1.0 · 20 pp. · PDF)](https://robwingfield.com/assets/papers/Stratospheric_Defense_Doctrine_Rev1.pdf)
