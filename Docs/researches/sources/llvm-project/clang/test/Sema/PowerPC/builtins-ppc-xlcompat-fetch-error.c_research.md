# Research: sources/llvm-project/clang/test/Sema/PowerPC/builtins-ppc-xlcompat-fetch-error.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/builtins-ppc-xlcompat-fetch-error.c`
Purpose: warning coverage for signedness-mismatched pointer arguments to XL-compatible atomic fetch builtins. Important symbols are `__fetch_and_add` and `__fetch_and_addlp` called with `volatile unsigned` pointers. Role: tests that Clang diagnoses pointer type conversion rather than silently accepting it.
