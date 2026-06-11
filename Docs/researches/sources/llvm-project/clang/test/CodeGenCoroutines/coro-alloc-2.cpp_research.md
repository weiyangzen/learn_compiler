# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-alloc-2.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-alloc-2.cpp`
- Purpose: proves a global placement `operator new(std::size_t, void*)` is not spuriously used for coroutine frame allocation.
- Key items: `resumable::promise_type`, global `operator new(std::size_t, void*)`, coroutine `f1(void*)`; checks fallback to plain `_Znwm` after `llvm.coro.size`.
- Role/risk/study: covers [coroutine allocation lookup scope] behavior; the main failure mode is accidentally matching ordinary global placement-new against coroutine function parameters.
