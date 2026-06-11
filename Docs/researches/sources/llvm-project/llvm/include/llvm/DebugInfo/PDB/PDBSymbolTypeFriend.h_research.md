# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeFriend.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeFriend.h`
Wrapper for friend declarations. It exposes owning class parent, friend name, and referenced type id. Dependencies are minimal. Integration-wise this is a relationship node under UDTs. Risk/study note: friend entities can be types or functions depending on underlying data, but only generic type-id access is surfaced here.
