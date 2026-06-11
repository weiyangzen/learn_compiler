# Research: sources/llvm-project/clang/test/DebugInfo/Generic/split-debug-single-file.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/split-debug-single-file.c`
Purpose: checks the difference between single-file `.dwo` section embedding and separate-output split DWARF. Important config is presence or absence of `-split-dwarf-output`. Integration is object section placement policy; risk is backend mode confusion.
