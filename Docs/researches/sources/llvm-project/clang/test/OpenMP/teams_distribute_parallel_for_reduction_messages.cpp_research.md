# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_reduction_messages.cpp

Source group: `group-005998-c3e11c9b2af3`
Grouped report: `Docs/researches/groups/group-005998-c3e11c9b2af3_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_reduction_messages.cpp`
Purpose: semantic/diagnostic coverage for `teams distribute parallel for reduction` parsing and clause validation across OpenMP 4.5, 5.1, 5.2, and 6.0, under default, C++98, and C++11 language modes, with matching `-fopenmp` and `-fopenmp-simd` runs.

Important symbols/configuration: The file builds a matrix of invalid reduction operands using `S1`–`S6`, globals like `a`, `b`, `c`, `f`, threadprivate variables `h`, `k`, `A::x`, references `j/p/r/q`, arrays `ba/ca/da/qa`, and template `tmain<T>()`. Expected diagnostics cover syntax errors, invalid reduction identifiers, incomplete types, `const` objects, private operators/constructors, non-arithmetic `min/max`, threadprivate/shared restrictions, duplicate reduction entries, object-identity requirements across threads, and version-specific behavior such as deprecation of `-` reductions in OpenMP 5.2 and identifier set changes in OpenMP 6.0.

Dependencies/integration: Depends on Clang’s pragma parser, OpenMP semantic analysis, template instantiation diagnostics, and version-gated rules (`omp45`, `omp51`, `omp52`, `omp60` prefixes). The many `expected-note` annotations show this file is also checking note attachment quality, not just hard errors.

Risks/study notes: This is a dense negative test, so small wording changes in diagnostics or rule shifts across OpenMP versions can break many assertions. The template path is important because it verifies type-dependent diagnostics for both `int` and `float`, including operator legality and reduction-identifier resolution. The final `reduction(task, + : m)` case is notable: it ensures task reduction syntax is rejected here for this construct/version mix, separating message coverage from the dedicated task-reduction codegen test.
