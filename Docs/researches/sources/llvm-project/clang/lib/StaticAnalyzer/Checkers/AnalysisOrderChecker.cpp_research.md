# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/AnalysisOrderChecker.cpp

Source group: `group-004989-3132de128993`
Grouped report: `Docs/researches/groups/group-004989-3132de128993_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/AnalysisOrderChecker.cpp`
- Purpose: debugging checker that prints analyzer callback ordering to `errs()` so callback sequencing/regressions can be inspected.
- Important symbols/configuration: `AnalysisOrderChecker` registers a large set of checker callbacks plus `eval::Call`; per-callback enablement is controlled by checker boolean options, either `*` or callback-specific names like `PreStmtCastExpr`, `PreCall`, `RegionChanges`.
- Dependencies: analyzer core callback interfaces, `CFGStmtMap`, `CallEvent`, `CheckerManager`.
- Integration role: diagnostic/support checker only; not modeling program semantics, just observing analyzer execution.
- Risks: output-heavy and debug-oriented; if enabled broadly it can flood logs and perturb performance.
- Study notes: `evalCall()` intentionally returns `false` even after printing, so it does not claim to model the call.
