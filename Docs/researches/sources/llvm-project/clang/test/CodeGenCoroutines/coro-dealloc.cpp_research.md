# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-dealloc.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-dealloc.cpp`
- Purpose: verifies sized global delete is chosen for coroutine frame teardown.
- Key items: global `operator delete(void*, std::size_t)`, simple `task`, coroutine `f`; checks `llvm.coro.free` plus `_ZdlPvm`.
- Role/risk/study: narrow overload-selection regression test for deallocation path.
