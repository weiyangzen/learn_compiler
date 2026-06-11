# Research: sources/llvm-project/clang/test/Sema/warn-null.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-null.c`
Regression for warning when non-pointer expressions that constant-fold to zero are used as null pointer constants. Cases include `'\0'`, arithmetic like `1 - 1`, and a macro expanding to integer zero. Purpose is to catch suspicious integer-to-pointer null usage beyond literal `0`.
