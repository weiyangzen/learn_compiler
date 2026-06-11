# Research: sources/llvm-project/clang/test/Sema/builtins-memcpy-inline.cpp

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-memcpy-inline.cpp`
Purpose: C++ semantic tests for `__builtin_memcpy_inline`, including feature detection via `__has_builtin`. It covers invalid argument types, nullability warnings conditioned on constant zero size, requirement that size be a constant integer except in uninstantiated templates, implicit array-to-pointer conversions, and arity diagnostics. Integration role: enforces frontend-only contracts for a builtin that is intended to inline fixed-size copies. Study note: the template case is the subtle one; Clang intentionally defers evaluating dependent sizes.
