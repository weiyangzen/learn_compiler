# Research: sources/llvm-project/clang/test/CodeGen/2003-10-09-UnionInitializerBug.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-10-09-UnionInitializerBug.c`
Purpose: checks zero-initialization of nested union inside a struct. Important symbol is global `struct Bar test = {0};`; risk is proper first-member/aggregate zero fill.
