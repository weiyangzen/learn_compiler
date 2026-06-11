# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiTargetObjectFile.cpp

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiTargetObjectFile.cpp`
Purpose: ELF object-file placement policy, especially Lanai “small section” handling. Important symbols: `SSThreshold` command-line option, `Initialize`, `isGlobalInSmallSection*`, `SelectSectionForGlobal`, `isConstantInSmallSection`, `getSectionForConstant`. Dependencies/integration: queried by DAG lowering when deciding `SMALL` vs `HI/LO` address materialization and by object-file section selection. Risks/study notes: small-section choice depends on code model, linkage, declaration status, and a `.ldata` special case; comments mention gp-relative expectations, but this subset only shows section placement, not a dedicated GP register scheme.
