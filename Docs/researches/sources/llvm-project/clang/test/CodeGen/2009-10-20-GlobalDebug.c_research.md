# Research: sources/llvm-project/clang/test/CodeGen/2009-10-20-GlobalDebug.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2009-10-20-GlobalDebug.c`
Purpose: debug-info regression for local static vs global variables under LTO-style IR emission. Important symbols are `global`, function-local `static int localstatic;`, and `DIGlobalVariableExpression` checks without linkage names.
