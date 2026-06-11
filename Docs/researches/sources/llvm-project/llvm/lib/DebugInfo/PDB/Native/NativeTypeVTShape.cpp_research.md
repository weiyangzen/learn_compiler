# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeTypeVTShape.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeTypeVTShape.cpp`
- Wraps `VFTableShapeRecord` as a `VTableShape` symbol.
- The only substantive property here is slot count; qualifier flags are all false and lexical parent is always 0.
- Integration is mainly for `NativeExeSymbol::findChildren(PDB_SymType::VTableShape)` and UDT vtable-shape references.
