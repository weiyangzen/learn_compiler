# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeTypedef.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeTypedef.h`
Wrapper for typedef symbols. Important properties include name, aliased type id, UDT-related flags, builtin kind, length, virtual-table-shape id, lexical/class parent, reference/qualifier flags, and UDT kind. Dependencies are standard symbol wrappers. Integration-wise it exposes alias declarations in the public PDB symbol graph. Risk/study note: this interface inherits many UDT-like queries even though many typedefs are simple aliases.
