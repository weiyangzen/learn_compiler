# Research: sources/llvm-project/clang/test/CodeGenCXX/type-aware-coroutines.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/type-aware-coroutines.cpp`
Tests how typed allocation interacts with coroutine promise allocation. `resumable`, `resumable2`, and `resumable3` cover fixed overload sets, variadic forwarding sets, and fallback to ordinary global allocation. High-risk area is choosing the same allocation family for `coro.alloc` and every `coro.free` path (`resume`, `destroy`, cleanup).
