# Research: sources/llvm-project/clang/test/SemaCXX/coroutine-builtins.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine-builtins.cpp`
Purpose: smoke test for builtin coroutine intrinsics. With `ERRORS` defined, `__builtin_coro_done`, `__builtin_coro_id`, and `__builtin_coro_alloc` must be undeclared; otherwise the same code must compile without diagnostics. Integration role is feature gating of builtin names.
