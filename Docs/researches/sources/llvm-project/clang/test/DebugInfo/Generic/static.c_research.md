# Research: sources/llvm-project/clang/test/DebugInfo/Generic/static.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/static.c`
Purpose: ensures a function-local static produces an internal global with matching debug metadata. Important symbols are `f` and static local `xyzzy`. Integration is lowering of local statics into global storage with `DIGlobalVariableExpression`; risk is naming or scoping mismatch.
