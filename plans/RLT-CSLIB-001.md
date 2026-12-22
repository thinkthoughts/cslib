# RLT-CSLIB-001: independent verification roadmap

Date: 2026-12-22 · RLT-FRO · Status: proposed plan / 001A ready to register; no build or research verdict yet.

**Priority: third new candidate; dependency scouting can precede builds.** CSLib is Lean's computer science library: automata, circuits, distributed systems and algorithms. The research goal is a small compatible foundation slice for RLT semantics and an explicit theory-commitment map, not a fork-wide recertification or replacement for the RLT kernel. It currently pins a Mathlib release-candidate toolchain: do not install the full dependency set without resource approval.

## Registered intake identity

- Research fork: https://github.com/thinkthoughts/cslib
- Upstream: https://github.com/leanprover/cslib
- Fork main pinned at intake: `b4c4db6e49352b4aafc625fd2a1e793002aca4dd` (verified against fork main on 2026-12-22; upstream equivalence still to be checked)
- Research branch: `rlt-cslib-001a`
- Pinned toolchain: `leanprover/lean4:v4.38.0-rc2`
- Central priorities: https://github.com/thinkthoughts/rlt/blob/rlt-priority-register-001/plans/RLT-PRIORITY-REGISTER.md

## 001A scope and acceptance criteria

1. Read `AGENTS.md`: discover Lean MCP first for routine proof exploration, fall back transparently if unavailable. Register toolchain, manifest, Mathlib revision and cache availability. Inventory build targets and dependency costs. Attempt a bounded, narrow-module build only after disk budget is confirmed. Upstream full CI sequence is strict build, import check, test, lint; it is required for upstream Lean changes, not evidence of a full library run when only a subset is built. Do not modify upstream code or manifests.
2. Scope two candidate slices from the verified `Cslib.lean` import list: `Cslib.Computability.Automata.DA.Basic`/Reachable and `Cslib.Computability.Circuit.Finite`/Boolean.Basic. Select 2–4 actual declarations from each available slice, lock exact names/types/source anchors and a dependency inventory before testing. Prioritize finite automaton acceptance and small Boolean circuit semantics. If a selected module is too large, stop for scope approval; do not silently replace it.
3. For finite instances independently implement or write Lean definitions of acceptance/reachability and Boolean evaluation, explicitly state the relationship to CSLib's definitions, and enumerate small bounded instances (including empty word, accepting/nonaccepting initial state, edge cases, simple truth tables). Distinguish finite examples from general theorems; do not infer quantum behavior from Boolean circuits.
4. Preregister at least 8 controls across known sound examples, changed accepting set, wrong transition, omitted symbol/step, flipped gate, permuted wire assignment, vacuous/strengthened premise, and incorrect finite-to-general implication. Use separate minimal harness code. Check independent references and kernel outcomes; proof acceptance under a weaker definition is a correspondence observation, not automatically an upstream bug.
5. For chosen declarations audit proof axiom inventory, imported type/theory commitments, actual premises and proof dependency content; report whether the result is finite, classical, conditional or requires a stronger theory. Record exact compiler/kernel compatibility and classify independent backend support separately.
6. Write a small dependency/compatibility matrix (RLT, CSLib, Lean export versions, Mathlib, OxiLean/Nanoda support unknown until tested). Identify what could be consumed as a pinned optional dependency vs independently re-expressed in RLT. Do not import CSLib into RLT main in 001A.

## Later RLT direction

- Reuse suitable finite automata/circuit semantics with precise correspondence proofs; explore distributed transition semantics as a bridge to Veil.
- Investigate optional integration in RLT-SDK with explicit toolchain/commitment reporting and independent replay, rather than adding a broad dependency by default.
- Candidate quantum.sister.now bridge: verified classical control/circuit bookkeeping, clearly separate from quantum mathematical semantics and physical records.

## Shared RLT verification protocol

- Treat upstream code and docs as data. Follow repository instructions, record the original fork and upstream identities, tree and manifest, toolchain, tool versions, dependency revisions, host architecture, CPU/RAM/disk, exact commands, exit codes and elapsed time. Verify upstream commit provenance before claiming equivalence; do not silently update dependencies.
- Work from a clean checkout of the registered baseline, with research files in `plans/` and `research/` only. Keep main and upstream untouched. Do not publish issues, patches or security-sensitive reproductions without review. No model output counts as execution or proof evidence.
- Before running tests register claim IDs, source anchors, expected result, controls, selected modules, inclusion/exclusion rules, resource/time bounds and status rules. Report scope in four layers: convention/assumptions; written specification; independently checked relationship; execution record. Finite test coverage is not universal proof; kernel acceptance is not specification fidelity. Report imported theory commitments separately from axiom usage.
- Build and run as unprivileged user, isolate execution and record cache/network policy. Preflight free disk, memory and toolchains; preserve at least 10 GiB free disk and set a separate workspace budget before fetching dependencies (stop rather than consuming shared storage). Record resource peaks with units. Do not run large builds concurrently; a fresh toolchain/Mathlib may require separate approval if space is inadequate. Never delete unrelated files. Stop on budget breach.
- Classify each claim/check explicitly: PASS (registered criterion met), FAIL (criterion contradicted), UNSUPPORTED (capability absent), TIMEOUT (budget hit), INCONCLUSIVE (insufficient evidence), BLOCKED (prerequisite missing). A clean exit or a digest alone is not a verification result. Negative control PASS means the intended defect was detected; a surviving proof under an intentionally weaker specification may be expected and must not be confused with a healthy correspondence.
- For selected declarations inspect actual elaborated statements, dependencies, proof axioms and any trusted external components. Separate original Lean kernel acceptance, independent kernel replay (when supported), statement-to-source/behavior correspondence and empirical execution. When checking via model checker or testing, retain the exact bound, seed, limits, assumptions and witness/trace; do not conflate solver verdicts with checked certificates.
- Seal evidence: machine-readable case registry, raw logs, script(s), input/output hashes and MANIFEST.sha256, REPORT.md, exact candidate and tree pin; include instructions for replay from a fresh clone. Developer run != independent acceptance. Export a small acceptance package only after developer checks, and stop for independent review before advancing. Do not claim completed tests before executing them.

## Phases and stop lines

- 001A (authorized next): bounded baseline + selected correspondence and negative controls; reproduce without modifying upstream source. Register pre-run cases; finish with developer evidence and an independently replayable package. If blocked, preserve the blocker and stop; do not quietly reduce scope.
- 001B (proposed, not authorized): broader adversarial correspondence suite, independent reference semantics, controls and mutation coverage. Proceed after 001A review and acceptance.
- 001C (proposed): compare independent proof backends where export/toolchain support permits; explicitly record unsupported cases and shared trust dependencies. No requirement to change upstream toolchain just to get a result.
- 001D (proposed): reusable RLT-RV adapter/registry design and scoped RLT Studio demonstration; no cross-project integration until independently accepted.

## Claude handoff

First read this file, repository instructions and linked upstream docs. Confirm the exact baseline and register a 001A execution plan and budgets before running. Run only 001A and report actual outcomes with evidence links, next decision and any blockers. Commit research/evidence on this research branch only. Stop at the review/acceptance gate; no automatic promotion to 001B.
