# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-gro2.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-gro2.cpp`
- Purpose: verifies RVO/sret use for `get_return_object`, including allocation-failure paths.
- Key items: templated `promise_type`, `promise_type_with_on_alloc_failure`, `coro`, `coro_two`, coroutines `f(int)` and `h(int)`; checks direct construction into `agg.result`.
- Role/risk/study: ABI-relevant because it validates sret construction destination and split success/failure initialization.
