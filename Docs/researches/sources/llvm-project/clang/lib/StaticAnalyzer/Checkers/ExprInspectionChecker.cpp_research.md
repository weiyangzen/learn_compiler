# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ExprInspectionChecker.cpp

Source group: `group-004992-c806623f046e`
Grouped report: `Docs/researches/groups/group-004992-c806623f046e_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ExprInspectionChecker.cpp`
- Purpose and role: debug/regression-test checker that exposes many `clang_analyzer_*` pseudo-APIs for inspecting symbolic values, reachability, taint, dead symbols, and analysis state.
- Important symbols and dependencies: `evalCall` string-dispatch over analyzer helper names; per-analysis `ReachedStats`; program-state traits `MarkedSymbols` and `DenotedSymbols`; `SymbolExpressor` reconstructs human-readable symbolic expressions; uses `SValExplainer`, taint APIs, issue hashing, and end-of-analysis reporting.
- Risks and study notes: several entry points intentionally produce diagnostics or crash (`clang_analyzer_crash`); behavior is tightly bound to exact helper function names and test harness expectations; `eval::Call` is used specifically so these helpers do not model real side effects.
