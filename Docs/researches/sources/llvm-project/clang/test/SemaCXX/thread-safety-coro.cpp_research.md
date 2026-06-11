# Research: sources/llvm-project/clang/test/SemaCXX/thread-safety-coro.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/thread-safety-coro.cpp`
Purpose: ensures thread-safety analysis does not ICE on coroutine expressions with temporaries. Important symbols: local coroutine support declarations in `std`, `Task::promise_type`, and `Foo()` using `co_yield`, `co_await`, and `co_return` with statement expressions. Dependencies/integration: `-Wthread-safety -std=c++20 -Wno-coroutines-unsupported-target`; marked `expected-no-diagnostics`, so the integration target is analyzer robustness on coroutine ASTs. Risks/study notes: another “do not crash” test rather than a semantic one.
