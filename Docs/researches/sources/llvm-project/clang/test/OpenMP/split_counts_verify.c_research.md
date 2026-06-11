# Research: sources/llvm-project/clang/test/OpenMP/split_counts_verify.c

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_counts_verify.c`
End-to-end verification example for `counts(3, omp_fill, 2)` on a 10-iteration loop, with both semantic acceptance and exact IR partitioning. Important symbols are `n`, `sum`, and the three generated split IVs whose ranges `[0,3)`, `[3,8)`, and `[8,10)` are checked explicitly; runtime logic returns success only if the transformed loop still sums to 45. Dependencies are split transformation and precise loop bound math in IR. Risk is off-by-one or incorrect fill-segment sizing; study this file first when understanding intended semantics.
