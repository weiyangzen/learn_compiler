# Research: sources/llvm-project/clang/test/CodeGenCXX/pragma-followup_inner.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-followup_inner.cpp`
Loop-hint metadata composition test for nested loops with `unroll_and_jam`, `pipeline_initiation_interval`, `unroll_count`, `vectorize`, and `distribute`. The important study point is how followup metadata threads inner-loop transformations without losing `parallel_accesses`.
