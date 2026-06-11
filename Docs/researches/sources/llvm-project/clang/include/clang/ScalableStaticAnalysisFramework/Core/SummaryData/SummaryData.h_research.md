# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/SummaryData/SummaryData.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/SummaryData/SummaryData.h`
- Purpose: minimal polymorphic base for whole-program summary-derived data objects.
- Important symbols: `SummaryData` with only virtual destructor.
- Dependencies/integration/risk: deliberately carries no query API, forcing consumers onto concrete subclasses.
