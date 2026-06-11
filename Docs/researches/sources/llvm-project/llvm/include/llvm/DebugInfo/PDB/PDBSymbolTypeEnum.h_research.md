# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeEnum.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeEnum.h`
Wrapper for enum types. Important properties include name, length, lexical/class parent, unmodified type, underlying builtin type, qualifiers, source-definition line, and many UDT-style capability flags. Dependencies include `IPDBLineNumber` and `PDBSymbolTypeBuiltin`. Integration-wise it provides the typed public API over `NativeTypeEnum`. Risk/study note: this class mixes enum-specific and generic UDT-like flags, so consumers should not assume every flag is semantically rich.
