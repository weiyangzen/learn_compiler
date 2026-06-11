# Research: sources/llvm-project/clang/test/OpenMP/vla_iterator_cache_bug.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/OpenMP/vla_iterator_cache_bug.c`
Purpose: regression for a cache/reuse bug in task `depend(iterator(...))` lowering with VLA-sized dependence arrays. Important symbols are `bounds1`, `bounds2`, `fun1`, and the `CHECK` / `CHECK-NOT` pair ensuring the second task does not incorrectly reuse the first VLA allocation size symbol. Dependencies/integration: OpenMP task dependence lowering and VLA allocation in generated IR. Risk/study note: the failure mode is stale iterator-cache state between separate task constructs.
