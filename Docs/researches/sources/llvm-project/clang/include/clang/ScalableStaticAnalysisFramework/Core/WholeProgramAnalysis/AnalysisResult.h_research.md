# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisResult.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/AnalysisResult.h`
- Purpose: minimal polymorphic base for whole-program analysis outputs.
- Important symbols: `AnalysisResult`.
- Dependencies/integration/risk: concrete subclasses must supply static `analysisName()` by convention, enforced elsewhere via traits.
