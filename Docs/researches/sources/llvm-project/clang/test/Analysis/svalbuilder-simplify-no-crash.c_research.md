# Research: sources/llvm-project/clang/test/Analysis/svalbuilder-simplify-no-crash.c

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/svalbuilder-simplify-no-crash.c`
Purpose: no-diagnostics crash regression ensuring simplification over mixed boolean/integer/bitshift expressions does not assert. `crashing(long a, _Bool b)` exercises `(a & 1 && 0)`, assignment from bitwise result into `_Bool`, then left-shift of that boolean. Dependencies are minimal: `core` and `debug.ExprInspection`, but the test intentionally expects nothing. Study note: this is pure stability coverage, not semantic precision coverage.
