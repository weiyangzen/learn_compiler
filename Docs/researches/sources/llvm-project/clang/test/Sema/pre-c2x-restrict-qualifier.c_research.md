# Research: sources/llvm-project/clang/test/Sema/pre-c2x-restrict-qualifier.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/pre-c2x-restrict-qualifier.c`
Standards transition test for `restrict` on array typedefs across C17, C23, and C2x-compat modes. It distinguishes valid pointer-qualified cases, C23-extension array-of-pointer cases, and invalid function-pointer / non-pointer qualification. Good study material for typedef-based qualifier distribution.
