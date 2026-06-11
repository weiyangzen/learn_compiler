# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisRegistry.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisRegistry.h`
- Purpose: unified registry for both summary and derived analyses.
- Important symbols: `AnalysisRegistry::Add`, `contains`, `names`, `instantiate`, internal global name list.
- Dependencies/integration/risk: uses `llvm::Registry<AnalysisBase>` plus an explicit duplicate-registration guard that fatals; global static initialization ordering is handled via function-local static vector.
