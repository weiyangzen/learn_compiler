# Research: sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64PreLegalizerCombiner.cpp

Source group: `group-006424-2334740c3d86`
Grouped report: `Docs/researches/groups/group-006424-2334740c3d86_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64PreLegalizerCombiner.cpp`

Purpose: main pre-legalizer combiner for optimized AArch64 GlobalISel pipelines. It performs tablegen-driven combines plus hand-written profitability/canonicalization transforms before legality constraints harden.

Important symbols/configuration:
- `AArch64PreLegalizerCombinerImpl : public Combiner` with generated rules from `AArch64GenPreLegalizeGICombiner.inc`.
- Hand-written match/apply helpers include:
  - `matchICmpRedundantTrunc` / `applyICmpRedundantTrunc`
  - `matchFoldGlobalOffset` / `applyFoldGlobalOffset`
  - vector reduction + dot-product combines (`matchExtAddvToDotAddv`, `matchExtUaddvToUaddlv`)
  - pushing `ADD/SUB/MUL` through extends to expose `{s,u}addl`-style opportunities
  - `tryToSimplifyUADDO` for no-overflow-only branches
- `tryCombineAll(...)` also handles memops similarly to the O0 pass, but with optimization-aware heuristics (`MaxLen = 0` unless `-O0`-like behavior is forced).
- `runCombiner(...)` enables:
  - CSE, value tracking, dominator tree
  - `EnableFullDCE=true`
  - `ObserverLevel::SinglePass`
  - `MaxIterations=1`

Dependencies:
- `GISelValueTracking`, `GISelCSEInfo`, `MachineDominatorTree`, `LibcallLoweringInfo`, `LegalizerInfo`.
- AArch64 subtarget feature queries, especially dot-product support.
- Generated combine tables plus manual MIR pattern matching.

Integration role:
- First serious AArch64 optimization stage in GlobalISel.
- Shapes MIR to improve both legalization and later selector matching, especially for vector arithmetic, global addressing, and overflow/memop idioms.

Risks:
- Several transforms rely on deep semantic facts from value tracking (sign bits, zero extension, one-use reasoning); unsound assumptions would miscompile.
- Global offset folding is code-model/object-bounds sensitive and carefully constrained; changes here require relocation awareness.
- Dot-product combines are feature-gated and type-shape-sensitive; easy to regress if vector type legality changes elsewhere.

Study notes:
- Compare this file with the O0 combiner to isolate optimization-only logic.
- The most instructive routines are `matchFoldGlobalOffset` and the vector reduction combines; they show how pre-legalizer MIR is steered toward AArch64 addressing and SIMD idioms.
