# Research: sources/llvm-project/clang/test/CodeGen/2006-12-14-ordered_expr.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2006-12-14-ordered_expr.c`
Purpose: checks `!__builtin_isunordered(X, Y)` lowers to ordered FP compare. Key check is `fcmp ord float %X, %Y`.
