# Research: sources/llvm-project/clang/test/Sema/warn-sizeof-arrayarg.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-sizeof-arrayarg.c`
Checks `sizeof` on array function parameters, including typedef’d array parameters and heavily parenthesized forms. Notes point back to the original parameter declaration site. Local real arrays and `sizeof(type)` are the control cases that should not warn.
