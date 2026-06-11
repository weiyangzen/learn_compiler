# Research: sources/llvm-project/clang/test/CodeGen/2007-02-16-VoidPtrDiff.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-02-16-VoidPtrDiff.c`
Purpose: compile-only regression for pointer arithmetic/difference on `void*`. Key code is `(ptr - ((void *) test + 0x2000));`; risk is GNU extension typing.
