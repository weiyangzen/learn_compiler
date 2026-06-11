# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/CMakeLists.txt

Source group: `group-004958-997bc262123f`
Grouped report: `Docs/researches/groups/group-004958-997bc262123f_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/CMakeLists.txt`
- Purpose: builds the SSAF analyses library aggregating call graph, pointer-flow, entity-pointer-level, unsafe-buffer, and shared analysis helpers.
- Important config: links `clangAST`, `clangAnalysis`, `clangBasic`, and `clangScalableStaticAnalysisFrameworkCore`; empty `DEPENDS`.
- Integration/risk: this is the main analysis-side aggregation point; adding analyses requires both source registration here and runtime registry hooks in the implementation files.
