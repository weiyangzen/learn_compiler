# Research: sources/llvm-project/clang/test/Sema/builtin-prefetch.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-prefetch.c`
Purpose: validates `__builtin_prefetch` arity and constant-range requirements. It checks optional argument counts, non-constant/non-integer locality/read-write args, and valid ranges `[0,1]` and `[0,3]`. Integration role: simple frontend contract test for a common optimization builtin.
