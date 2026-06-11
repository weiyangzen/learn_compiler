# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/WPASuite.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/WholeProgramAnalysis/WPASuite.h`
- Purpose: final bundle returned by `AnalysisDriver`, containing the `EntityIdTable` and produced `AnalysisResult`s.
- Important symbols: `getIdTable`, typed/untyped `contains`, typed/untyped `get`, private `Data` map.
- Dependencies/integration/risk: no mutation API after construction; absent-result lookups surface structured `ErrorBuilder` failures.
