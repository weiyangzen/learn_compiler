# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeVTableShape.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeVTableShape.h`
Wrapper for vtable shape metadata. It exposes entry count, lexical parent, and qualifiers. Dependencies are minimal. Integration-wise it is the public API over `NativeTypeVTShape` and is referenced by base classes/UDTs. Risk/study note: count alone is insufficient to reconstruct target functions.
