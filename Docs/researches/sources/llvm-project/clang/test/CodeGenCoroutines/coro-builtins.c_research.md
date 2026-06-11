# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-builtins.c

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-builtins.c`
- Purpose: positive mapping test from Clang coroutine builtins to LLVM intrinsics.
- Key items: `__builtin_coro_id/alloc/noop/size/begin/resume/destroy/done/promise/free/end/suspend`, helper `myAlloc`.
- Role/risk/study: useful as a builtin-to-IR reference sheet; ABI relevance is direct because these builtins name the exact coroutine intrinsic surface.
