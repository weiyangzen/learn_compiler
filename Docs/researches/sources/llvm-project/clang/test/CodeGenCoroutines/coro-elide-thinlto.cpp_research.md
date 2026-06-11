# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-elide-thinlto.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-elide-thinlto.cpp`
- Purpose: ThinLTO end-to-end test for coroutine heap-allocation elision across TUs.
- Key items: split-file setup, shared `Task` type, callee `task0`, caller `task1`; checks optimized `task1.resume` has no `_Znwm`.
- Role/risk/study: integration test for front-end lowering plus ThinLTO summary/index-driven optimization.
