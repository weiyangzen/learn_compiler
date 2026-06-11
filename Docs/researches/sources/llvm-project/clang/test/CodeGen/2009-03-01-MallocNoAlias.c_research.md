# Research: sources/llvm-project/clang/test/CodeGen/2009-03-01-MallocNoAlias.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2009-03-01-MallocNoAlias.c`
Purpose: verifies `__attribute__((malloc))` causes `noalias` on return. Key function is `foo(void) { return 0; }`.
