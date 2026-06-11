# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeVTable.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeVTable.h`
Wrapper for vtable symbols. It exposes class parent, lexical parent, type id, offset, and qualifiers. Dependencies are minimal. Integration-wise it represents concrete vtable members/items associated with UDT layout. Risk/study note: unlike `VTableShape`, this is about an actual symbol occurrence, not just slot count metadata.
