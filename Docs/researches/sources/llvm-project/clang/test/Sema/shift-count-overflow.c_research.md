# Research: sources/llvm-project/clang/test/Sema/shift-count-overflow.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/shift-count-overflow.c`
Same structure for shift counts greater than or equal to type width (`1<<32`). It differentiates GNU-folding warnings in C from hard constant-expression errors in C++.
