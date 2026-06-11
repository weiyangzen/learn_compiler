# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-always-inline.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-always-inline.cpp`
- Purpose: checks inlining behavior around coroutine-generated helper code.
- Key items: `std::awaitable::await_suspend` marked `always_inline`, coroutine `foo`, coroutine function `bar` also marked `always_inline`, and caller `baz`; checks helper wrappers inline the await-suspend call but `bar` itself still becomes a normal callable coroutine.
- Role/risk/study: distinguishes “inline this helper body” from “inline the coroutine function”; regressions here can silently break coroutine splitting assumptions.
