# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/LoanPropagation.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/LoanPropagation.h`
- Purpose: forward dataflow analysis mapping each origin to the set of loans it currently holds.
- Important symbols:
  - State types: `LoanSet = ImmutableSet<LoanID>`, `OriginLoanMap = ImmutableMap<OriginID, LoanSet>`.
  - `LoanPropagationAnalysis` API: constructor, `getLoans(OriginID, ProgramPoint)`, `buildOriginFlowChain(...)`.
- Dependencies: `Facts`, CFG, `AnalysisDeclContext`, LLVM immutable collections.
- Integration role: computes the main borrow-state lattice consumed by checker and moved-loan analysis.
- Risks / subtle points:
  - Comments note immutable-set performance tradeoffs and possible bitset optimization.
  - `buildOriginFlowChain` is diagnostic-oriented provenance tracing; if flow modeling is incomplete, explanations degrade even if primary analysis still works.
- Study notes: this is the forward counterpart to `LiveOrigins`; facts like `Issue`, `OriginFlow`, `Expire`, and `KillOrigin` likely dominate its transfer function.
