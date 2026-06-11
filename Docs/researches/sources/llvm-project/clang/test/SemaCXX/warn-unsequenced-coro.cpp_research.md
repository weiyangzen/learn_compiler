# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsequenced-coro.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsequenced-coro.cpp`
No-diagnostics coroutine regression for `-Wunsequenced`. The file builds minimal `Task` and `generator` coroutine types on top of `std-coroutine.h` and checks patterns like `co_await go(++x)` and `co_yield start++` do not spuriously warn. Integration role is sequencing analysis around coroutine lowering.
