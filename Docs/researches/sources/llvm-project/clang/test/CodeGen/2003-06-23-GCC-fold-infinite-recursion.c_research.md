# Research: sources/llvm-project/clang/test/CodeGen/2003-06-23-GCC-fold-infinite-recursion.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-06-23-GCC-fold-infinite-recursion.c`
Purpose: regression for expression folding on chained negations/subtractions. Key code is `return -(A-B) - (C-D);`; integration is compile-only arithmetic lowering.
