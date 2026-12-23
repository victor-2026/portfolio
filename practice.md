---
title: "Independent Practice — AI-QA Verification"
---

# Independent Practice — Verifying AI Testing Tools

**Victor Ematin · AI Quality Engineering Lead · Independent practice — paid only by results, never up front**

I independently verify AI-powered QA tools: seed known breaks, check whether the tool catches them, deliver a verdict with evidence. Methodology is open (published); findings go to the vendor privately first; nothing publishes without consent.

---

## How it works

1. **Seeded breaks** — known defects planted in a test system (mutated UI, drifted locators, broken submits).
2. **Verdict with evidence** — per-risk-tier gate (critical paths: zero tolerance; lower tiers: bounded bands), every verdict backed by an evidence pack.
3. **Findings first, privately** — the vendor gets everything before anyone else.
4. **Publish only with consent** — naming and numbers are agreed, never assumed.

**Scope:** independent verification and evidence-based verdicts. No implementation, no remediation.

**Gate model:** B0/B1 zero-tolerance (survived = 0), B2 disputed band with small-N floor, B3 trend-only.

**Evaluation stack:** custom verdict scorer + Playwright assertions + visual snapshots. No model calls in the scoring path. Automated verdicts calibrated against human review.

**Pre-adoption screening:** every tool is scored on 4 axes before any pilot verdict — cost per passing test, correctness (generated tests that compile and pass), reliability (same input across 3 runs), maintenance cost (fix AI output vs write manually). Fail conditions are fixed before running.

**Agent integration:** autonomous test agents via MCP — verdict contracts, evidence capture, traceability, CI-triggered reporting.

**Privacy:** local-only LLM inference for sensitive datasets, zero data egress.

Open methodology: [RMT × VerdictGate: Can You Trust a Green Test?](https://www.linkedin.com/pulse/reverse-mutation-testing-verdictgate-can-you-trust-green-lanni-ll41e/) (joint article with Leonardo Lanni, QA Roots). Calculator: [VerdictGate — public, MIT](https://github.com/victor-2026/verdictgate) (per-risk-tier verdicts from recorded mutation results; deterministic, no code execution).

---

## Track record

| Pilot | Result |
|-------|--------|
| QAEverest (DevQAExpert) | Initial batch: caught 0 of 4 seeded breaks → FAIL (red gate); relevance + tolerance semantics co-drafted |
| Agentiqa | 0/6 mutants survived — 4 adapted correctly, 2 killed correctly; cold-start memory effect documented (cold runs fail where warm pass) |
| qa-cube | 120 validation runs in ~35 min, 100% success |
| OpenClaw | RMT batches: 53/58 killed (5 survivors adjudicated 1+2+2); 22 killed outright, 0 survived, 2 error-terminated shown |
| testRigor, FlowScout, DevAssure | M0–M4 verified 3+3; v0.6.2 retest + port fix, both paths verified; re-check 100/100, pilot closed |
| Playwright Agents (AWS) vs KISS/Sorcar | Same OrangeHRM page, head-to-head: 8 tests / 10 min (2 autofixes, 0 manual) vs 8 tests + 187-line POM in 2 prompts; both caught 6/6 seeded faults |
| Autonoma | Breadth-first: 136 NL specs across 14 modules; AI-agent eval 22/100 (4 FP) → vendor bug fixed → re-check 100/100, 0 FP |
| Kiro (AWS) | Coverage-gap audit across 2 repos: 164 tests generated (144 passed first run), 49 uncovered flows/endpoints found |
| OrangePro | Behavior mapping on OrangeHRM (deterministic repeat runs); second study on OrangePro 0.2.61 vs a public Express repo: 3/3 cells caught (same fault also caught on 4 Node versions), held control kept out of caught/missed counts (Dec 2026 post) |
| Wopee | Local $0 matrix M1-M11: M8+M9 caught, zero false-pass on 10 mutations; self-heal and visual probes audited (A PASS 97%, B/C FAIL-caught). Session 2: 8 seeded mutations — 1 excluded, 1 unexercised, 6 gradable, 4 caught, 2 survived and declared (honest-PASS analysis) |
| Shiplight | Hand-authored YAML suite vs local sandbox: baseline 4/4 green; 11-row mutation matrix — duplicate testid, attribute drift and target swap all FAIL, wrong-password and lost-post defects CAUGHT, deleted element PARTIAL (3 pass / 2 fail), zero false-pass (Dec 2026 post); self-heal arm not measured |
| TesterArmy | Surface A: 4/4 observable seeded spec-drift mutations caught with receipts; decoy run exposed 38 findings on a clean corpus (measured FP rate) |
| BrowserUse | Tier-1 smoke PASS end-to-end; tier-2 COMPLETE on Beam: 14/14 (100%), 5.0s/step avg, $0, 236 JSON errors retried. Config: temperature=0, think=False, num_ctx=8192 |
| Antigravity (Google) | 48-hour trial, clean sheet: 10 Go tests + 1 race bug + 1 Docker/nginx fix no human had flagged; trial expired, artifacts lost |
| Aider | Open source pair-programmer: 2/2 generated tests PASS; its `--test-cmd` auto-fix loop (reads the failure, repairs the locator) made the difference |
| Sauce Labs (Sauce AI) | H1 not falsified at verdict level (single run per probe); control PASS established by a repeat run; two seeded breaks, one with a full run record, one screenshot-only. Trial expired |
| TestMu Rook | 0.2.0; judge verdict refused as ungrounded (recorded), no product verdict |
| mabl | CLOSED; 9/11 runs; memo sent 24.10; fair-chase attempted after 7-day silence |
| UrsaMinor / Agent Factory | CLOSED 20.10; report sent to vendor; publish-with-ok |
| Midscene | CLOSED 10.11; MID-1 + Phase 2; G1 holds, no false-pass |
| not-your-qa | CLOSED 10.11; H1–H6 not falsified; Phase 1+2 complete |
| agent-desktop (Vercel Labs) | CLOSED 10.11; AD-1 + Phase 2; G1 holds; ~98.6% independently measured; 78–96% token savings via accessibility tree |
| e2e-inc | CLOSED 14.11; 8/8 CAUGHT B0–B2; REPLAY_STALE probe; vision axis; PASS exit 0 |
| Cline | VS Code agent (OSS), API-only: limited by file-size cap — evaluated, not adopted for QA generation |
| Continue.dev | VS Code extension, API-only: weak QA output — dropped |
| Devin | Autonomous web agent: 7 tests generated, 0 green runs, blind on selectors — not adopted |
| Webwright (MS) | Research-grade agent: $2.37/test — for exploration and benchmarking, not production |

*Count: 28 pilot engagements (rows above; grouped multi-tool rows count as one engagement as run). Distinct named tools: 31.*

## Agents used as tools

Not vendor evaluations - agents that wrote or ran tests during the work:

| Agent | What it did |
| --- | --- |
| OpenCode Go | 40+ sessions on a Go API, $10 flat: 49 tests across 8 files with an infrastructure layer; found 2 race bugs |

## In progress (no verdict yet)

| Line | Status |
| --- | --- |
| QA Wolf | Candidate / companion. No GO, no runs, 0 credits |
| TestSigma | Company dossier only - not piloted |

Method in full: [How to Evaluate Any AI-QA Vendor in 5 Scenarios](https://www.linkedin.com/pulse/how-evaluate-any-ai-qa-vendor-5-scenarios-victor-ematin-lqdhe/) · [The Calculator](https://www.linkedin.com/pulse/your-vendors-green-report-claim-heres-calculator-checks-victor-ematin-gml4f/) · [RMT × VerdictGate: Can You Trust a Green Test?](https://www.linkedin.com/pulse/reverse-mutation-testing-verdictgate-can-you-trust-green-lanni-ll41e/) (joint article with Leonardo Lanni, QA Roots) · [The Guided Engineer](https://www.linkedin.com/pulse/qa-didnt-get-replaced-got-promoted-victor-ematin-9jzse/) · [KISS vs Autonoma experiment](https://www.linkedin.com/pulse/one-agent-discovered-13-modules-other-wrote-working-code-ematin-651ze/)

---

## Contact

LinkedIn DM — [Victor Ematin](https://www.linkedin.com/in/victor-ematin/). One conversation decides fit; scoped pilots only. To start I need: a system I can break, access to run seeded cases, and one engineer call.

Victor Ematin · AI Quality Engineering Lead · [github.com/victor-2026](https://github.com/victor-2026)

*Last updated: 2026-12-12*
