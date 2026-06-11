# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-aligned-alloc-2.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-aligned-alloc-2.cpp`
Purpose: verify coroutine deallocation selection under `-fcoro-aligned-allocation` with sized deallocation enabled, covering global delete and promise-local `operator delete` overload resolution. Important symbols are `task` through `task5`, their `promise_type`s, and checks around `llvm.coro.free`, `llvm.coro.size`, `llvm.coro.align`, and the chosen delete overloads. Dependencies are C++20 coroutines, the mock coroutine header, and Clang coroutine allocation/deallocation synthesis. Study note: the core rule being locked down is overload preference when size and/or alignment information is available at coroutine destroy time.
