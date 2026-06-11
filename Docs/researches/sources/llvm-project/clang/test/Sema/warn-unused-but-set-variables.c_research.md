# Research: sources/llvm-project/clang/test/Sema/warn-unused-but-set-variables.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-unused-but-set-variables.c`
Tests local-variable “set but not used” warnings, including structs, loops, volatile objects, cleanup-attributed variables, block captures, and increment/decrement-only writes. It also preserves GCC-like behavior for assignments used as subexpressions and for `sizeof(x)` counting as use. This is the local-scope counterpart to the static-global suites.
