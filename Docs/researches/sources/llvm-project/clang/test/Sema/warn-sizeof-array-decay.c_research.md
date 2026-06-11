# Research: sources/llvm-project/clang/test/Sema/warn-sizeof-array-decay.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-sizeof-array-decay.c`
Tests warnings when `sizeof` is applied to pointer arithmetic on arrays and would yield pointer size instead of array size. It covers `+`, `-`, variable offsets, comma expressions, and a non-warning ptrdiff-style subtraction between arrays. This guards the array-to-pointer decay heuristic in `sizeof` diagnostics.
