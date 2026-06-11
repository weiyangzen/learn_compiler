# Research: sources/llvm-project/clang/test/Sema/count-builtins.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/count-builtins.c`
Purpose: argument-count and type-checking tests for generic count builtins `__builtin_popcountg`, `__builtin_clzg`, and `__builtin_ctzg` in C23 mode. It covers scalar signedness, `_BitInt`, `__int128`, floating, vectors, and fallback-argument typing.
Important symbols/config: vector typedef `int2`, and test functions `test_builtin_popcountg`, `test_builtin_clzg`, `test_builtin_ctzg`. Integration role: pins builtin signature diagnostics for newer generic builtins. Risks/study notes: the second argument to `clzg/ctzg` must be scalar `int`, which is easy to overlook.
