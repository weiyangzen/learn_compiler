# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/array-cookie.cpp

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/array-cookie.cpp`
Purpose: ensures array-cookie stores in `new a[2]` are not treated as key instructions; only the plain source line location matters. Important symbols are `struct a` and `b()`. Integration is key-instruction filtering for ABI bookkeeping; risk is false stepping points if cookie stores become key.
