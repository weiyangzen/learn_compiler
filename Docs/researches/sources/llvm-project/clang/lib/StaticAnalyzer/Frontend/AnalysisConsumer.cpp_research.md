# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Frontend/AnalysisConsumer.cpp

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Frontend/AnalysisConsumer.cpp`
Purpose: main AST consumer driving static analyzer setup, declaration collection, syntax-only and path-sensitive execution, timing/statistics, CTU hooks, and report flushing for a translation unit. Important symbols: `AnalysisConsumer`, `DigestAnalyzerOptions`, `HandleTranslationUnit`, `runAnalysisOnTranslationUnit`, `HandleDeclsCallGraph`, `HandleCode`, `RunPathSensitiveChecks`, and `getModeForDecl`; stats track analyzed functions/blocks/CFG size. Dependencies/integration: central frontend orchestrator over `CheckerManager`, `AnalysisManager`, `ExprEngine`, `BugReporter`, `CallGraph`, `MacroExpansionContext`, `CrossTranslationUnitContext`, timers, and code injection via `ModelInjector`. Risks/study notes: behavior is heavily option-driven (`AnalyzeSpecificFunction`, CTU, generated-file skipping, inlining mode, stats, macro expansion capture). Function ordering uses call-graph reverse postorder plus heuristics to avoid redundant top-level reanalysis, with explicit exceptions for ObjC methods and assignment operators.
