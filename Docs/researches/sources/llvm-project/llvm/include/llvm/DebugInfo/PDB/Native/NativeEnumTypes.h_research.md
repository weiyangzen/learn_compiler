# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeEnumTypes.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeEnumTypes.h`
Purpose: native enumerator over type symbols, either by requested leaf kinds or explicit type indices. Important symbols: two constructors, `Matches` vector of `TypeIndex`, current `Index`, and session reference. Dependencies/integration: bridges CodeView type collections into native `PDBSymbol` enumeration. Risks/study notes: kind-based matching requires scanning a type collection elsewhere; this wrapper only exposes prepared matches.
