# Research: sources/llvm-project/clang/test/DebugInfo/Generic/lineno-dbginfo.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/lineno-dbginfo.c`
Purpose: verifies a global variable’s debug line number is its source line even when headers are force-included. Important symbol is global `outer`. Integration is global variable source-location attribution; risk is line shifts from preincluded files.
