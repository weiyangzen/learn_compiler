# Research: sources/llvm-project/clang/test/CodeGen/2007-11-28-GlobalInitializer.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-11-28-GlobalInitializer.c`
Purpose: regression for global initializers referencing fields of external arrays via pointer arithmetic. Important symbols are `extern FOO yy[]; int *y = &((yy + 1)->x); void *z = &((yy + 1)->x);`.
