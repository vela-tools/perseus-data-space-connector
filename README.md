# PERSEUS

**Sovereign data exchange with iSHARE and Eclipse EDC.**

⚪ **Concept** · Security & Compliance cluster · Part of [Vela Tools](https://github.com/vela-tools)

---

PERSEUS is an idea — a concept-stage Vela Tool that hasn't started development yet. This repository exists to gather demand signals, use cases, and feedback from the community before any code is written.

If this tool would solve a problem you have, **vote and share your use case** at [velacontext.com/vela-tools](https://velacontext.com/vela-tools). Tools with the most demand get built next.

---

## The concept

Cross-organizational data sharing — the actual "data spaces" promise — requires more than an API. It needs verifiable identity, policy negotiation, usage control, and a trust framework all parties accept. iSHARE and Eclipse EDC are the EU reference standards, but integrating them into an NGSI-LD platform from scratch is a multi-month project.

PERSEUS would be the data space connector: a pre-integrated bridge between your Vela Context Data Hub and the EU sovereign data exchange standards. Negotiate policies, exchange entities, prove compliance.

---

## What this tool would do

- **iSHARE-compliant** — Verifiable identity and policy negotiation out of the box.
- **Eclipse EDC bridge** — Connect to any EDC-compatible data space.
- **NGSI-LD native** — Entities flow in and out without translation overhead.

---

## Who this is for

Data space participants, EU project leads, cross-organizational integrators.

---

## Status

⚪ **Concept stage. No development yet.**

This repository serves as the official home for the concept — README, license placeholder, and issue tracking are live. Source code, documentation, and releases follow only after demand justifies development.

To prioritize this tool above others in the [Vela Tools roadmap](https://github.com/vela-tools), vote on the product page or share your use case.

→ **Vote and share use case:** [velacontext.com/vela-tools](https://velacontext.com/vela-tools)
→ **Email:** info@velacontext.com — subject "PERSEUS Use Case"

---

## Scope (planned)

If built, PERSEUS would integrate with the rest of the Vela suite as follows:

| For this | Use this |
|---|---|
| Sovereign data exchange | **PERSEUS** |
| API gateway for inbound exchange traffic | [LIBRA](https://github.com/vela-tools/libra-api-gateway)) |
| Compliance evidence for exchange operations | [NORMA](https://github.com/vela-tools/norma-compliance-audit) |
| Real-time context API | a Context Broker (protected by [LIBRA](https://github.com/vela-tools/libra-api-gateway)) |
| Schema alignment between exchange parties | [LYNX](https://github.com/vela-tools/lynx-schema-registry) |

---

## Editions (planned)

When (and if) PERSEUS is built, it will follow the same open-core model as other Vela Tools:

| Edition | What it is | Where |
|---|---|---|
| **FOSS** | Free, self-hosted, [EUPL v1.2](LICENSE) | This repository (post-development) |
| **Pro** | Commercial license — advanced features, priority support, SLA | [velacontext.com](https://velacontext.com) |
| **Hub** | Fully managed as part of [Vela Context Data Hub](https://velacontext.com) | [velacontext.com](https://velacontext.com) |

Final feature splits between FOSS and Pro will be announced ahead of development start.

---

## Contributing

In the concept stage, the most valuable contribution is **demand signal**:

- **Vote** for this tool at [velacontext.com/vela-tools](https://velacontext.com/vela-tools)
- **Share your use case** — what would you build with PERSEUS?
- **Suggest improvements to the concept** — open a [feature request](../../issues/new?template=feature_request.md)

When development begins, see [CONTRIBUTING.md](CONTRIBUTING.md) for the full code contribution process. All contributions will require a Developer Certificate of Origin (DCO) sign-off (`git commit -s`).

---

## Community

- **Issues:** [GitHub Issues](../../issues) — for concept feedback and use case discussions
- **Discussions:** [GitHub Discussions](../../discussions)
- **Newsletter:** [velacontext.com/newsletter](https://velacontext.com/newsletter) — get notified when development begins
- **General contact:** info@velacontext.com
- **Security:** security@velacontext.com (see [SECURITY.md](SECURITY.md))

---

## License

When built, PERSEUS FOSS edition will be licensed under the **[European Union Public Licence v1.2 (EUPL-1.2)](LICENSE)** — an OSI-approved, EU-developed open-source license available in 23 EU languages.

---

## About

PERSEUS is part of [Vela Tools](https://github.com/vela-tools) — open-core infrastructure for the NGSI-LD ecosystem, built by [SenLab d.o.o.](https://github.com/senlab) in Ljubljana, Slovenia 🇸🇮.

Learn more at [velacontext.com](https://velacontext.com).
