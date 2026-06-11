# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/InfoStreamBuilder.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/InfoStreamBuilder.h`
Purpose: builds the PDB info stream. Important symbols: setters for version/features/signature/age/GUID, `setHashPDBContentsToGUID`, `finalize`, `finalizeMsfLayout`, and `commit`. Dependencies/integration: uses `MSFBuilder` and shares a mutable `NamedStreamMap` that records named stream indices. Risks/study notes: the “hash contents to GUID” mode changes both GUID/signature generation and age semantics, so downstream code must not assume manual values still apply.
