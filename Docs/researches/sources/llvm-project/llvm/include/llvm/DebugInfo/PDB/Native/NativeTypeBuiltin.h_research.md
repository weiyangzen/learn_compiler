# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypeBuiltin.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypeBuiltin.h`
Represents builtin/simple types plus CV modifier flags. Important members are duplicated `Session`, `Mods`, `Type`, and `Length`; it overrides `getSymTag`, builtin type reporting, size, and CV const/volatile/unaligned qualifiers. Dependencies are minimal: `NativeRawSymbol`, `PDBTypes`, and CodeView modifier options. Integration role is as the native implementation of primitive PDB types and as the underlying type for enums and other constructs. Risk/study note: this class shadows `Session` even though the base already has one, which is easy to misuse in implementation.
