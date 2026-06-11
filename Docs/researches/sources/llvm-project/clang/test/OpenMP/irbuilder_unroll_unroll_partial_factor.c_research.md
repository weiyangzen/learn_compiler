# Research: sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_unroll_partial_factor.c

Source group: `group-005877-778558911cdd`
Grouped report: `Docs/researches/groups/group-005877-778558911cdd_research.md`

## `sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_unroll_partial_factor.c`
- Purpose: checks `omp for` plus `unroll partial(2)` on a 2-iteration loop.
- Important symbols/config: `unroll_partial_factor_for`; IR shows explicit floor/tile decomposition with factor `2` and runtime static scheduling calls.
- Integration/risk/study notes: verifies that even tiny loops on `omp for` go through the tiled partial-unroll lowering path; good for catching degenerate remainder logic.
