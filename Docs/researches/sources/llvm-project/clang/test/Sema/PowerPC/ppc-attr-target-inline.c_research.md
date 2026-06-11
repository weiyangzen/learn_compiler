# Research: sources/llvm-project/clang/test/Sema/PowerPC/ppc-attr-target-inline.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/ppc-attr-target-inline.c`
Purpose: verifies `always_inline` obeys target-feature compatibility. Important symbols are `test1` using `__builtin_ttest()` and `test2` with `target("no-htm")` calling it. Role: ensures inlining is rejected when callee-required features are absent in the caller.
