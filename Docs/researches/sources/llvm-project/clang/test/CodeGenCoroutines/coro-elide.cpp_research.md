# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-elide.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-elide.cpp`
- Purpose: local-TU coroutine elision tests.
- Key items: anonymous `coro` used in `flowoff`, `Task`/`task0`/`task1`; checks `flowoff` becomes trivial and `task1.resume` has no allocation call.
- Role/risk/study: captures two elision triggers: control falling off the coroutine and destruction via owning handle.
