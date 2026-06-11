# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/FunctionSummary.h

Source group: `group-004815-a12c57d1864a`
Grouped report: `Docs/researches/groups/group-004815-a12c57d1864a_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/FunctionSummary.h`
Purpose: translation-unit-local cache of per-function summary metadata relevant to analysis/inlining. Important symbols are nested `FunctionSummary` fields (`VisitedBasicBlocks`, `InlineChecked`, `MayInline`, `TimesInlined`, optional syntax runtime), lookup/mark APIs, and percentage/count aggregators. Integration role is lightweight feedback for inline decisions and coverage-style metrics; risk is that it stores only coarse summaries and assumes callers keep `Decl *` identity stable.
