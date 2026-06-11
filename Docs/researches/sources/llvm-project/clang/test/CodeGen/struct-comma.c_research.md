# Research: sources/llvm-project/clang/test/CodeGen/struct-comma.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/struct-comma.c`
Purpose: smoke test for aggregate assignment through a comma expression. `a(struct S* b)` assigns `*b = (r(), x);`, so CodeGen must preserve the side-effecting call to `r()` and then copy aggregate `x`. Risk is losing side effects or misclassifying the aggregate rvalue.
