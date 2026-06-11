# Research: sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_unroll_partial_heuristic.c

Source group: `group-005877-778558911cdd`
Grouped report: `Docs/researches/groups/group-005877-778558911cdd_research.md`

## `sources/llvm-project/clang/test/OpenMP/irbuilder_unroll_unroll_partial_heuristic.c`
- Purpose: tests stacked `#pragma omp unroll partial` directives on the same loop.
- Important symbols/config: `unroll_unroll_partial_heuristic`; checked IR tiles by `8`, implying compounded or repeated heuristic application is observable in the front-end lowering.
- Integration/risk/study notes: this is a directive-composition regression test; main risk is duplicate pragmas being ignored, merged incorrectly, or over-applied.
