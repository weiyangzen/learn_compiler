# Research: sources/llvm-project/clang/test/OpenMP/split_openmp_version.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_openmp_version.cpp`
Version-gating test for `split`. Under `-fopenmp-version=60`, `counts(omp_fill)` is accepted with no diagnostics; under version 52, the same source must reject `counts` as an unexpected clause on `#pragma omp split`. Dependencies are OpenMP version feature gating in parser/Sema. Risk is accidental backport enablement or inconsistent diagnostics across versions.
