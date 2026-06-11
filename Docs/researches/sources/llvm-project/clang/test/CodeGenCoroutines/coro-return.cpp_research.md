# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-return.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-return.cpp`
- Purpose: simple baseline for `co_return` lowering with `return_void` and `return_value`.
- Key items: `std::coroutine_traits<void>`/`int`, functions `f0` and `f1`.
- Role/risk/study: minimal reference for frame allocation, promise storage, return call, and deletion.
