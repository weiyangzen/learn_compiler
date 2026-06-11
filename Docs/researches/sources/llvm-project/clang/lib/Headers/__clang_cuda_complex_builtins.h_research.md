# Research: sources/llvm-project/clang/lib/Headers/__clang_cuda_complex_builtins.h

Source group: `group-004920-c5b1d44ce371`
Grouped report: `Docs/researches/groups/group-004920-c5b1d44ce371_research.md`

## `sources/llvm-project/clang/lib/Headers/__clang_cuda_complex_builtins.h`
Purpose: provides device implementations of complex runtime helper functions `__muldc3`, `__mulsc3`, `__divdc3`, and `__divsc3` that Clang expects when lowering C99 complex arithmetic. Important symbols are `__DEVICE__`, target-selected scaling/log helpers (`_SCALBNd`, `_SCALBNf`, `_LOGBd`, `_LOGBf`), and the NaN/Inf recovery logic inside each helper. Dependencies are compiler builtins, CUDA/OpenMP/SPIR-V target macros, and optional `#pragma omp declare target`; integration role is low-level runtime support for device code generation. Risks/study notes: the functions intentionally compensate for overflow/NaN corner cases by recomputation, use different intrinsic backends on NVPTX vs SPIR-V vs generic targets, and OpenMP builds give them `weak`/`cold`/`noinline` attributes, which can matter when studying codegen.
