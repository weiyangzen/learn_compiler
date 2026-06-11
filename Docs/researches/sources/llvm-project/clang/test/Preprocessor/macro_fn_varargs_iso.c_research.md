# Research: sources/llvm-project/clang/test/Preprocessor/macro_fn_varargs_iso.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_fn_varargs_iso.c`
Purpose: tests ISO-style `__VA_ARGS__` placement in simple variadic macros. Important symbols are `va1(...)` and `va2(a, b, ...)`. Integration role: verifies argument ordering and comma retention in ordinary variadic expansion. Study note: unlike GNU comma-swallow tests, this file sticks to straightforward substitution.
