# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeTypePointer.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeTypePointer.cpp`
- Models simple pointer types and full `PointerRecord`s, covering pointee type, size, member-pointer class parent, qualifiers, reference flavors, and pointer-to-member inheritance model.
- `getLength()` handles both encoded simple-type pointer widths and explicit record sizes; `isMemberPointer()` gates class-parent/inheritance queries.
- Integration is through `SymbolCache`. Risk: many behaviors return false for simple pointer encodings because only full records carry extra flags.
