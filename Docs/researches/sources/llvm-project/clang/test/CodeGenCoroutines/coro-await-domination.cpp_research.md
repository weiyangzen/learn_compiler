# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-await-domination.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-await-domination.cpp`
- Purpose: regression test for SSA domination during cleanup generation around `co_await`.
- Key items: awaitable `A` with destructor and templated `await_suspend`, coroutine `f(int)` assigning `x = co_await A{}` then `consume(x)`.
- Role/risk/study: this targets malformed IR from cleanup temporaries; interesting because the source is simple while the bug is in cleanup placement and dominance of stored temporaries.
