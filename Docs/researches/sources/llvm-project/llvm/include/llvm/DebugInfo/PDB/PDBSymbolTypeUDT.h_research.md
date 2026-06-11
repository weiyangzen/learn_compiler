# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeUDT.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeUDT.h`
Wrapper for user-defined types. Important properties are class parent, unmodified type, name, size, source-definition line, UDT kind, access, virtual-table shape, lexical nesting, and various UDT feature/qualifier flags. Dependencies include `IPDBRawSymbol` and standard symbol infra. Integration-wise it is the main public abstraction consumed by `UDTLayout`. Risk/study note: layout-sensitive consumers should combine this with child/base enumeration rather than rely on flags alone.
