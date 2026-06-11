# Research: sources/llvm-project/clang/test/OpenMP/split_distribute_inner_split.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_distribute_inner_split.cpp`
Interoperability test for `split` inside `omp distribute`. The IR only needs to show `.split.iv`, confirming the inner transform still runs inside a distribute-controlled outer loop. Dependencies are nesting rules between a worksharing/distribution construct and the split transform. Risk is unsupported combined-construct interaction or accidental rejection in non-`teams` contexts.
