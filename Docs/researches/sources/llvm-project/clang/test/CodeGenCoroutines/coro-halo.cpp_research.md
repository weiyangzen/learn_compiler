# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-halo.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-halo.cpp`
- Purpose: end-to-end heap allocation elision (HALO) test on a generator pipeline.
- Key items: `generator<T>`, coroutines `seq`, `take_until`, `multiply`, `add`, and `main`; check final optimized `main` returns constant `1190` with no `_Znwm`.
- Role/risk/study: demonstrates real composition of coroutine generators where scalar replacement and coroutine elision erase heap traffic.
