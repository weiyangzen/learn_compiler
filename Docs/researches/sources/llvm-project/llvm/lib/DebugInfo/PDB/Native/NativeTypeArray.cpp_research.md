# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeTypeArray.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeTypeArray.cpp`
- Wraps CodeView `ArrayRecord` as a PDB array type.
- Exposes index-type symbol ID, element type symbol ID, total byte length, and element count computed as `array_length / element_length`.
- Integration is via `SymbolCache`. Risk: `getCount()` divides by `Element.getLength()` with no explicit zero-length guard.
