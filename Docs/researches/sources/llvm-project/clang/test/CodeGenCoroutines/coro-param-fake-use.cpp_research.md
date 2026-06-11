# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-param-fake-use.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-param-fake-use.cpp`
- Purpose: regression for `-fextend-variable-liveness` with coroutines.
- Key items: member coroutine `C::f(bool)`, `this` and `b`; checks fake use is emitted only for `this` after `llvm.coro.end`, not for normal copied parameters.
- Role/risk/study: reflects that regular parameters live in the coroutine frame while `this` does not.
