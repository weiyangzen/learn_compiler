# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/AnalysisManager.h

Source group: `group-004815-a12c57d1864a`
Grouped report: `Docs/researches/groups/group-004815-a12c57d1864a_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/AnalysisManager.h`
Purpose: central owner of path-sensitive analysis context, policy, and configurable sub-managers. Important members are `AnalysisDeclContextManager`, `PathDiagnosticConsumers`, store/constraint manager creator callbacks, `CheckerManager *`, `AnalyzerOptions &`, and helper policy methods like `shouldInlineCall()` and `isInCodeFile()`. It integrates AST/preprocessor/checkers/diagnostics for `ExprEngine`; study notes: `isInCodeFile()` has special unified-source heuristics and extension filtering, and the header exposes ownership/lifetime expectations but not implementation details of diagnostic flushing or construction.
