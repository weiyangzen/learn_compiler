# Research: sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_partial_factor.c

Source group: `group-005877-778558911cdd`
Grouped report: `Docs/researches/groups/group-005877-778558911cdd_research.md`

## `sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_partial_factor.c`
- Purpose: tests `#pragma omp unroll partial(3)` on a 2-iteration loop.
- Important symbols/config: `unroll_partial_factor`; despite factor `3`, the checked IR remains a simple OpenMP loop skeleton without visible tiling because the trip count is only `2`.
- Integration/risk/study notes: good edge-case coverage for factor > trip count; risk is that semantic mismatches around partial factors may hide behind unchanged-looking IR.
