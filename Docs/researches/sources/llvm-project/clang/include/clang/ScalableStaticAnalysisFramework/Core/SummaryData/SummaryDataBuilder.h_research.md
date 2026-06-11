# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/SummaryData/SummaryDataBuilder.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/SummaryData/SummaryDataBuilder.h`
- Purpose: typed/untyped builder abstraction for converting LU entity summaries into `SummaryData`.
- Important symbols: `SummaryDataBuilderBase` lifecycle (`addSummary`, `finalize`, `takeData`) and typed `SummaryDataBuilder<DataT, SummaryT>` with downcasting bridge and `getData()`.
- Dependencies/integration/risk: uses static assertions to enforce naming/type conventions; unique_ptr downcast bridge assumes correct registry pairing between `SummaryT` and incoming `EntitySummary` kind.
