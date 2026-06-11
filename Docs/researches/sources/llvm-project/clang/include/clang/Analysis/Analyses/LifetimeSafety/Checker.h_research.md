# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/Checker.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/Checker.h`
- Purpose: final enforcement stage for the lifetime-safety pipeline, detecting use-after-free by combining prior analyses.
- Important symbols:
  - Single entry point: `runLifetimeChecker(const LoanPropagationAnalysis&, const MovedLoansAnalysis&, const LiveOriginsAnalysis&, FactManager&, AnalysisDeclContext&, LifetimeSafetySemaHelper*)`.
- Dependencies: internal lifetime analysis products (`Facts`, `LiveOrigins`, `LoanPropagation`) plus public `LifetimeSafety.h`.
- Integration role: checker sits after fact generation and dataflow analyses; it consumes propagated loans, moved-loan info, and liveness to emit diagnostics through `LifetimeSafetySemaHelper`.
- Risks / subtle points:
  - The interface strongly couples checker correctness to consistency of all prior analyses’ `ProgramPoint`/origin/loan semantics.
- Study notes: minimal header, but important architectural marker: policy enforcement is separated from dataflow computation.
