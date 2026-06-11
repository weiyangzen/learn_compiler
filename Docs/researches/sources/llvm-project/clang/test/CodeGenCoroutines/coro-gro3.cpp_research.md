# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-gro3.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-gro3.cpp`
- Purpose: tests exact value category preservation of GRO invocation (`decltype(auto) gro = promise.get_return_object()`).
- Key items: `Promise<LValue>`, `Handle<LValue>`, `lvalue()`, `rvalue()`, `wrong()` trap.
- Role/risk/study: very focused CWG2563/value-category test; any accidental copy/move would call `wrong()`.
