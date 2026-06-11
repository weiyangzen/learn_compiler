# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-suspend-cleanups.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-suspend-cleanups.cpp`
- Purpose: tests cleanup generation around suspension during array initialization and during `co_return` in initializer expressions.
- Key items: `Printy`, `coroutine`, `Awaiter`, `ArrayInitCoro`, `ArrayInitWithCoReturn`; checks cleanup activation flags, end-of-init tracking, array destructor path through `await.cleanup`.
- Role/risk/study: one of the more intricate cleanup tests. Important because suspension can occur mid-initializer where partially-constructed array elements must be tracked precisely.
