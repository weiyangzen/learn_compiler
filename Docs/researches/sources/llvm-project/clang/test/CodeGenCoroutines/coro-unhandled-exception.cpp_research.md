# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-unhandled-exception.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-unhandled-exception.cpp`
- Purpose: validates `promise_type::unhandled_exception()` invocation for exceptions in coroutine bodies on both MSVC and Itanium EH ABIs.
- Key items: `coro_t`, `Cleanup`, `may_throw`, coroutine `f`.
- Role/risk/study: similar to `coro-eh-cleanup.cpp` but centered on the unhandled-exception hook and subsequent final suspend sequence.
