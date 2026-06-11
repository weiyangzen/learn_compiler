# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisBase.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisBase.h`
- Purpose: minimal common base for all whole-program analyses, regardless of whether they consume summaries or other analyses.
- Important symbols: `AnalysisBase`, internal `Kind` tag, virtual `getAnalysisName`, `getDependencyNames`, `takeResult`.
- Dependencies/integration/risk: driver relies on the internal kind tag instead of RTTI-heavy API branching.
