# Research: sources/llvm-project/clang/test/DebugInfo/Generic/codeview-unnamed.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/codeview-unnamed.c`
Purpose: ensures unnamed local C structs remain unnamed in both DWARF and CodeView debug metadata. Key symbol is local variable `one` with an anonymous `struct { int bar; }`. Integration is anonymous type emission; risk is minimal but sensitive to accidental name/identifier synthesis.
