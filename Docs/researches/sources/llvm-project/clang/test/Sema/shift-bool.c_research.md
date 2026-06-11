# Research: sources/llvm-project/clang/test/Sema/shift-bool.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/shift-bool.c`
C warning coverage for shifting boolean-valued comparison expressions under `-Wshift-bool`. It mostly relies on standard shift-count diagnostics, showing that comparison results are treated as integers in C. Study together with the C++ variant, where bool-specific right-shift warnings appear.
