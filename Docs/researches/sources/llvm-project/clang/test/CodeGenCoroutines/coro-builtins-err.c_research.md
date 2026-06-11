# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-builtins-err.c

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-builtins-err.c`
- Purpose: negative test for builtin coroutine API sequencing.
- Key items: invalid `__builtin_coro_alloc/begin/free` before `__builtin_coro_id`, duplicate `__builtin_coro_id`.
- Role/risk/study: ensures front-end diagnostics enforce single-ID and dependency ordering before LLVM intrinsic emission.
