# Research: sources/llvm-project/clang/test/CodeGen/2003-11-27-ConstructorCast.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-11-27-ConstructorCast.c`
Purpose: smoke test for nested aggregate cast initialization of a struct containing a union. Key code is `(struct thread_struct) { {{0}} };`; risk is brace depth and union-member selection.
