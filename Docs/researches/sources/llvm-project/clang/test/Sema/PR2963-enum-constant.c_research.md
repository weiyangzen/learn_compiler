# Research: sources/llvm-project/clang/test/Sema/PR2963-enum-constant.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PR2963-enum-constant.c`
Purpose: verifies an enum value derived from floating-point macro expansion is rejected as not an integer constant expression. Important symbols are `short_fixed`, `SHORT_FIXED_ONE`, `FLOAT_TO_SHORT_FIXED`, and `SOME_VALUE`. Role: constant-expression diagnostics, especially through macros and casts.
