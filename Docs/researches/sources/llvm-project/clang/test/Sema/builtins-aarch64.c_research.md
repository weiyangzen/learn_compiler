# Research: sources/llvm-project/clang/test/Sema/builtins-aarch64.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-aarch64.c`
Purpose: AArch64 `__clear_cache` builtin declaration/use test. It accepts `char *` and `void *` pointer arguments and rejects a zero-argument call, with optional prior declaration under `TEST1`. Integration role: ensures builtin and user declaration interop plus non-variadic arity on AArch64.
