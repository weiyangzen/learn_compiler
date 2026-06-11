# Research: sources/llvm-project/clang/test/DebugInfo/Generic/variables.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/variables.c`
Purpose: baseline test for global variable line numbers, string-literal array type emission, and local variable ordering in function debug metadata. Important symbols are global `global`, function `s`, params `p/q`, and local `r`. Integration is ordinary variable/type debug emission; risk is mostly source-line sensitivity.
