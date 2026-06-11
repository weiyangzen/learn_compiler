# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeEnumGlobals.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeEnumGlobals.h`
Purpose: enumerates native global symbols filtered by CodeView symbol kinds. Important symbols: `NativeEnumGlobals`, `MatchOffsets`, current `Index`, and `NativeSession` reference. Dependencies/integration: likely walks globals/publics/native symbol streams to produce `PDBSymbol` wrappers. Risks/study notes: enumeration is offset-based; matching correctness depends on precomputed offsets and session lookup behavior.
