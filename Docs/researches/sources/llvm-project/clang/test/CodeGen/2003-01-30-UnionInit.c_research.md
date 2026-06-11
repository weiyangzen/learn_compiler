# Research: sources/llvm-project/clang/test/CodeGen/2003-01-30-UnionInit.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-01-30-UnionInit.c`
Purpose: checks nested-aggregate initialization of a union’s struct member. Key symbol is `union foo V = { {1, 2} };`; integration role is constant initializer selection for first union arm.
