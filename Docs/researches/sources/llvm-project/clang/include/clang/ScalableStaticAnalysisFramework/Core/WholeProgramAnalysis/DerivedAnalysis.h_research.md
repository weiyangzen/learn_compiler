# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/DerivedAnalysis.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/DerivedAnalysis.h`
- Purpose: typed/untyped framework for fixpoint-style analyses derived from prior whole-program results.
- Important symbols: `DerivedAnalysisBase` lifecycle (`initialize`, iterative `step`, `finalize`) and template `DerivedAnalysis<ResultT, DepResultTs...>` with dependency-name generation and typed dispatch.
- Dependencies/integration/risk: driver must supply a topologically sorted dependency map; missing deps trigger fatal errors, so registry/driver consistency is assumed rather than recovered from.
