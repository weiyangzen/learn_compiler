# Research: sources/llvm-project/clang/test/CodeGen/2003-08-20-PrototypeMismatch.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-08-20-PrototypeMismatch.c`
Purpose: old-style definition/prototype mismatch regression. Important symbols are `static int foo(int);` defined as K&R `foo(C) char C;`; integration role is prototype reconciliation during emission.
