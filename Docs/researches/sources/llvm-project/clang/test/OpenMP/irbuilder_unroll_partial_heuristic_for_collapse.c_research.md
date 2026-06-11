# Research: sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_partial_heuristic_for_collapse.c

Source group: `group-005877-778558911cdd`
Grouped report: `Docs/researches/groups/group-005877-778558911cdd_research.md`

## `sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_partial_heuristic_for_collapse.c`
- Purpose: heuristic partial unroll test within `omp for collapse(2)` over outer `i` and inner fixed-size `j`.
- Important symbols/config: `unroll_partial_heuristic_for`; collapsed schedule uses 64-bit runtime init and reconstructs `i` plus an unrolled `j` tile width of `2`; body includes `sind` and multiple array loads.
- Integration/risk/study notes: exercises the most complex path here: collapse mapping, heuristic tiling, and nontrivial body; remainder/tile-bound checks are the likely regression point.
