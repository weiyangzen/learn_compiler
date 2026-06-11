# Research: sources/llvm-project/clang/lib/Analysis/LifetimeSafety/MovedLoans.cpp

Source group: `group-004847-b17de20714d4`
Grouped report: `Docs/researches/groups/group-004847-b17de20714d4_research.md`

## `sources/llvm-project/clang/lib/Analysis/LifetimeSafety/MovedLoans.cpp`
- Purpose: forward dataflow tracking loans whose storage-equivalent value has been moved from, to suppress or refine later lifetime diagnostics.
- Important symbols: local `Lattice` wraps `MovedLoansMap`; `AnalysisImpl::transfer(const MovedOriginFact&)` finds immediately moved loans, then marks live loans with matching `AccessPath` as moved, recording the move expression; join prefers the lexically earliest move expression.
- Dependencies/integration/risk/study notes: depends on `LoanPropagationAnalysis`, `LiveOriginsAnalysis`, `LoanManager`, and `Dataflow.h`; precision is path-based rather than alias-based, so it intentionally tracks “same access path” invalidation rather than arbitrary equivalence; read together with `Checker.cpp` to see how moved expressions downgrade dangling diagnostics.
