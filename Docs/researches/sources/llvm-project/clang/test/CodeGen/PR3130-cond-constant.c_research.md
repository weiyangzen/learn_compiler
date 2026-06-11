# Research: sources/llvm-project/clang/test/CodeGen/PR3130-cond-constant.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PR3130-cond-constant.c`
Purpose: tiny constant-expression regression where a floating literal appears as the condition of a global ternary initializer (`int a = 2.0 ? 1 : 2;`); integration role is ensuring global initializer folding handles C scalar-to-bool conversion correctly; risk/study note: no explicit checks means only successful IR emission is required.
