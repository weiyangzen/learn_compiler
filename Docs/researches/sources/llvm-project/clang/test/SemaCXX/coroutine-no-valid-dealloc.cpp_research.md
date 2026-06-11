# Research: sources/llvm-project/clang/test/SemaCXX/coroutine-no-valid-dealloc.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine-no-valid-dealloc.cpp`
Purpose: checks the required diagnostic when a promise type declares `operator delete` members but none are suitable. `task::promise_type` only has a two-parameter delete overload, so `task f()` must fail with “no suitable member `operator delete`”. Integration role is mandatory deallocation validation.
