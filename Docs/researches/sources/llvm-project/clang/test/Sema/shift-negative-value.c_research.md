# Research: sources/llvm-project/clang/test/Sema/shift-negative-value.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/shift-negative-value.c`
Same structure for left-shifting a negative value (`-1<<29`). It guards UB diagnostics in constant-expression contexts across C and C++ modes.
