# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisName.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisName.h`
- Purpose: strong typedef for whole-program analysis/result identity.
- Important symbols: `AnalysisName`, string-backed comparison and `str()`, stream operator.
- Dependencies/integration/risk: kept distinct from `SummaryName` to separate result graphs from per-entity summary types.
