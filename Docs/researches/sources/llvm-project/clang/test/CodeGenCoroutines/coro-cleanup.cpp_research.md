# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-cleanup.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-cleanup.cpp`
- Purpose: checks promise destruction and frame deallocation on exceptions and on endless-loop coroutines.
- Key items: promise ctor/dtor, `Cleanup`, `may_throw`, coroutines `f` and `g`; dual RUNs with and without `-fassume-nothrow-exception-dtor`.
- Role/risk/study: tests EH-sensitive cleanup graphs, including constructor-failure deallocation and final cleanup after `unhandled_exception`; the flag changes whether `__cxa_end_catch` is invoke vs call.
