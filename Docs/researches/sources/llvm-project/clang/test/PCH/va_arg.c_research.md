# Research: sources/llvm-project/clang/test/PCH/va_arg.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/va_arg.c`
Purpose: checks that builtin varargs types and `__builtin_va_arg` logic loaded from a PCH still type-check and codegen in C mode. It depends on `va_arg.h`, then calls helper functions `f` and `h` with callbacks `g0` / `i0`. Integration role is builtin vararg state, including MS ABI varargs, surviving PCH.
