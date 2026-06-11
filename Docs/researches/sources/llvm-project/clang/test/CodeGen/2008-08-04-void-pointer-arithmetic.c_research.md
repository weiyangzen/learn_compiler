# Research: sources/llvm-project/clang/test/CodeGen/2008-08-04-void-pointer-arithmetic.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2008-08-04-void-pointer-arithmetic.c`
Purpose: compile-only smoke for `void*` subtraction returning `int`. Key function is `f0(void *a, void *b) { return a - b; }`; integration is GNU extension lowering.
