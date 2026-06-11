# Research: sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_partial_factor_for_collapse.c

Source group: `group-005877-778558911cdd`
Grouped report: `Docs/researches/groups/group-005877-778558911cdd_research.md`

## `sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_partial_factor_for_collapse.c`
- Purpose: checks partial unrolling inside an inner loop nested under `#pragma omp for collapse(2)`.
- Important symbols/config: `unroll_partial_factor_for_collapse`; uses 64-bit collapsed induction (`DOTOMP_IV`) and reconstructs `i` plus unrolled `j` tiles of width `4`; runtime uses `__kmpc_for_static_init_8`.
- Integration/risk/study notes: combines collapse mapping with unroll tiling, making it sensitive to index reconstruction bugs; study point is how collapsed iteration space is decomposed back into `i` and `j`.
