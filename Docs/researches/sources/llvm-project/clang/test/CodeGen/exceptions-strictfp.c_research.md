# Research: sources/llvm-project/clang/test/CodeGen/exceptions-strictfp.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/exceptions-strictfp.c`
Purpose: ensures strict floating-point attributes survive on functions and `invoke` sites when exceptions and blocks are enabled. Symbols `test1`, `test2`, helper decls, and strictfp attribute checks matter; integration role is interaction between EH lowering and constrained FP policy.
