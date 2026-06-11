# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeTypeTypedef.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeTypeTypedef.cpp`
- Wraps a global `UDTSym` symbol as a typedef-like PDB symbol.
- Exposes typedef name and referenced type ID via `SymbolCache`.
- Integration is limited to global-symbol enumeration (`S_UDT` in `NativeEnumGlobals`/`SymbolCache`).
