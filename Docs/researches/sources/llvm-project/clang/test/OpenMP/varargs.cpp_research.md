# Research: sources/llvm-project/clang/test/OpenMP/varargs.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/OpenMP/varargs.cpp`
Purpose: validates that `__builtin_va_start` is rejected inside an OpenMP captured statement. Important symbols are `f(int a, ...)`, `#pragma omp parallel for`, and the expected error on `__builtin_va_start(ap, a)`. Dependencies/integration: captured-region semantic restrictions for both `-fopenmp` and `-fopenmp-simd`; the `SIMD-ONLY0-NOT` check ensures no runtime/offload calls appear for simd-only mode. Risk/study note: tiny test but ABI-relevant because varargs handling inside outlined regions is unsafe.
