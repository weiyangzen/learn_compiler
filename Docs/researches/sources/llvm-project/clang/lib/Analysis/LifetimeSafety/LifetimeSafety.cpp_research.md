# Research: sources/llvm-project/clang/lib/Analysis/LifetimeSafety/LifetimeSafety.cpp

Source group: `group-004847-b17de20714d4`
Grouped report: `Docs/researches/groups/group-004847-b17de20714d4_research.md`

## `sources/llvm-project/clang/lib/Analysis/LifetimeSafety/LifetimeSafety.cpp`
- Purpose: top-level orchestration of the lifetime safety pipeline for one function.
- Important symbols: `LifetimeSafetyAnalysis::run()` builds `FactManager`, runs `FactsGenerator`, then `LoanPropagationAnalysis`, `LiveOriginsAnalysis`, `MovedLoansAnalysis`, and finally `runLifetimeChecker`; `runLifetimeSafetyAnalysis` exposes the subsystem and optionally collects stats.
- Dependencies/integration/risk/study notes: integrates `AnalysisDeclContext`, `CFG`, all lifetime sub-analyses, frontend helper hooks, and debug channels; it guards execution with `LifetimeSafetyMaxCFGBlocks`, so large CFGs are silently skipped except for debug logging; this is the subsystem entrypoint and the best place to map phase ordering.
