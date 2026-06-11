# Research: sources/llvm-project/clang/test/OpenMP/split_parallel_split.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_parallel_split.cpp`
Valid nesting test for `split` inside an `omp parallel` region. The IR must contain `__kmpc_fork_call` for the parallel region and `.split.iv` for the inner transformed loop, confirming split works in outlined parallel bodies. Dependencies are parallel outlining plus split lowering. Risk is either illegal nesting diagnostics being applied too broadly or transform omission inside outlined regions.
