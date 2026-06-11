# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisDriver.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisDriver.h`
- Purpose: top-level executor that takes an `LUSummary`, resolves dependency order, runs analyses, and returns a `WPASuite`.
- Important symbols: `run()` overloads, static `toposort`, `execute`, `executeSummaryAnalysis`, `executeDerivedAnalysis`.
- Dependencies/integration/risk: central orchestration point bridging registries, LU data, and analysis results; strict vs exhaustive run modes are explicitly documented, and dependency/cycle handling correctness is crucial.
