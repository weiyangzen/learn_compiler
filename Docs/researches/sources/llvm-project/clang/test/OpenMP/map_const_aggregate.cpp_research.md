# Research: sources/llvm-project/clang/test/OpenMP/map_const_aggregate.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/map_const_aggregate.cpp`
Target-offload mapping test for const-qualified aggregates under implicit mapping, explicit `map(...)`, `defaultmap(tofrom:aggregate)`, `target update`, and `declare mapper`. Important symbols are the small structs (`foo`, `foo_mutable`, nested variants), the expected `.offload_maptypes.*` constants, and the mapper `m1` on `const S`. This file exercises Clang’s decision to suppress `FROM` for truly const aggregates but retain it for mutable or user-mapped cases; the TODO on per-member mutable copy-back marks an intentional semantic gap.
