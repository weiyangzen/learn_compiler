# Research: sources/llvm-project/clang/test/Sema/warn-nullchar-nullptr.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-nullchar-nullptr.c`
Checks warnings for comparing pointers to null character constants under `-Wall` in C11. It covers character literals of multiple widths, casts, typedefs, `==` and `!=`, and changes suggestion text depending on whether `NULL` is defined. Comparison operators like `>` are intentionally not warned on here.
