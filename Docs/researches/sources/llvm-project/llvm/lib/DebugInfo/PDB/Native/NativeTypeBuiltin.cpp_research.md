# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeTypeBuiltin.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeTypeBuiltin.cpp`
- Concrete builtin-type symbol storing `ModifierOptions`, `PDB_BuiltinType`, and length.
- Only meaningful accessors are builtin type, const/unaligned/volatile flags, and size; `dump()` is empty.
- Integration is as the terminal type object created by `SymbolCache::createSimpleType()`.
