# Research: sources/llvm-project/clang/test/OpenMP/reduction_complex.c

Source group: `group-005907-21ae65c23a4b`
Grouped report: `Docs/researches/groups/group-005907-21ae65c23a4b_research.md`

## `sources/llvm-project/clang/test/OpenMP/reduction_complex.c`
- Purpose: target-device codegen test for reduction on `_Complex float` inside `target teams loop reduction(+:sum)` for NVPTX and SPIR-V device compilation.
- Important symbols/config: host/device two-stage `-fopenmp-cuda-mode` setup, `bind(parallel)`, `order(concurrent)`, `collapse(2)`, `lastprivate(j)`, and `map(tofrom:sum)`; `CHECK` validates generated `_omp_reduction_shuffle_and_reduce_func` using warp shuffle and complex-value lane exchange.
- Integration/risk/study: exercises device-side OpenMP reduction lowering for complex scalars and GPU warp-level combine mechanics. High ABI/codegen sensitivity: target runtime hooks, shuffle patterns, or complex-layout lowering changes will break it quickly.
