# Research: sources/llvm-project/clang/test/SemaCXX/decomposition-openmp.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/decomposition-openmp.cpp`
- Purpose: tests structured bindings under OpenMP capture analysis.
- Important symbols: lambdas over bindings `a`, `b` outside OpenMP (allowed) versus direct capture/use in `#pragma omp parallel` (currently rejected).
- Dependencies/configuration: C++20 with `-fopenmp`.
- Integration role: documents and locks current OpenMP limitation while ensuring non-OpenMP lambda capture remains fine.
- Risks/study notes: marked FIXME, so this is both regression coverage and a reminder of a known unsupported feature.
