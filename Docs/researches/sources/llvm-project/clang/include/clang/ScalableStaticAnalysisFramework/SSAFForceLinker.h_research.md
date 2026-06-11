# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/SSAFForceLinker.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/SSAFForceLinker.h`
- Purpose: umbrella include for force-linking SSAF builtins.
- Important symbols: sole include of `SSAFBuiltinForceLinker.h`.
- Dependencies/integration/risk: intentionally tiny indirection layer; inclusion site determines whether static registrations remain reachable.
