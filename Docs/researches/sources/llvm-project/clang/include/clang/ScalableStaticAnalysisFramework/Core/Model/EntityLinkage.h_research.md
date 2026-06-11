# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/Model/EntityLinkage.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/Model/EntityLinkage.h`
- Purpose: models linkage visibility for SSAF entities.
- Important symbols: `EntityLinkageType` enum (`None`, `Internal`, `External`), wrapper `EntityLinkage`, comparison and streaming operators.
- Dependencies/integration/risk: wrapper object permits future extension over bare enum use; resolution behavior in linker depends on this being interpreted consistently.
