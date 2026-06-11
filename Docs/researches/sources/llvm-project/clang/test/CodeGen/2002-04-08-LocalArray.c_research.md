# Research: sources/llvm-project/clang/test/CodeGen/2002-04-08-LocalArray.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-04-08-LocalArray.c`
Purpose: regression for non-static local array initializer emission. Key code is a local `double student_t[30] = {...};`; integration is compile-only; risk is frontend failing to materialize stack constant data correctly.
