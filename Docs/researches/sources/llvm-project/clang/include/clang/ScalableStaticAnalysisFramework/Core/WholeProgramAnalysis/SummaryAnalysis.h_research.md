# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/SummaryAnalysis.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/SummaryAnalysis.h`
- Purpose: typed/untyped framework for analyses that reduce per-entity summaries into whole-program results.
- Important symbols: `SummaryAnalysisBase` (`getSummaryName`, `initialize`, `add`, `finalize`) and template `SummaryAnalysis<ResultT, EntitySummaryT>`.
- Dependencies/integration/risk: driver retains ownership of entity summaries and passes const references, allowing multiple analyses over the same LU data if driver policy supports it.
