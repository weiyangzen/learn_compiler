# Research: sources/llvm-project/clang/test/Index/openmp-stripe.c

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/openmp-stripe.c`
Purpose: verify libclang indexing for OpenMP 6.0 `#pragma omp stripe`. It mirrors the split/tile tests with a single loop and one clause argument.

Important symbols/configuration: `#pragma omp stripe sizes(5)` with `-fopenmp=libomp -fopenmp-version=60`. Dependencies are OpenMP parser support and `c-index-test`; integration is the `OMPStripeDirective` cursor plus `IntegerLiteral` and `ForStmt` children. Risk is the same line/column brittleness and OpenMP-version coupling.

Study notes: this is a narrowly-scoped cursor-kind regression test, not a semantic execution test.
