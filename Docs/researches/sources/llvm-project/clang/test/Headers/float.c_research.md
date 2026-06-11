# Research: sources/llvm-project/clang/test/Headers/float.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/float.c`
- Purpose: Comprehensive standards-conformance test for `<float.h>` across C89/C99/C11/C23 and C++ modes, including finite-math diagnostics.
- Notes: Validates mandatory macro presence, ordering, builtin equivalence (`__FLT_*__` etc.), C23-only additions (`INFINITY`, `NAN`, `FLT_NORM_MAX`), and warning behavior under no-NaN/no-inf or finite-math options; this is one of the core header contract tests.
