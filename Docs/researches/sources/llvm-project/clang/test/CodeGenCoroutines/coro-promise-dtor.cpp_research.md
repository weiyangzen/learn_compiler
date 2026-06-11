# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-promise-dtor.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-promise-dtor.cpp`
- Purpose: checks promise destructor is emitted in MSVC coroutine lowering.
- Key items: `coro_t::promise_type` ctor/dtor, `Cleanup`, `may_throw`, coroutine `f`.
- Role/risk/study: narrow destructor-presence regression; useful when comparing with broader cleanup tests.
