# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-transform-variants-1.h

## Purpose
This header provides reusable definitions for matrix multiplication kernels instantiated under different OpenMP directives and transformations. It is not a standalone dg test; instead it centralizes macros, helper routines, or loop templates that listed companion files include to instantiate multiple related cases. In this subset, the header exposes main, COMMON_TOP_TRANSFORM, IMPLEMENTATION_FILE, FUN_NAME_SUFFIX, DIRECTIVE, TRANSFORMATION1, TRANSFORMATION2, TRANSFORMATION3 so the surrounding tests can vary directives without duplicating the core kernel.

## Important APIs/Data Structures
Defined entry points include `main`. Preprocessor hooks that shape the generated test include `COMMON_TOP_TRANSFORM`, `IMPLEMENTATION_FILE`, `FUN_NAME_SUFFIX`, `DIRECTIVE`, `TRANSFORMATION1`, `TRANSFORMATION2`, and `TRANSFORMATION3`.

## Control Flow
When this header is included, it emits helper code rather than executing immediately. The generated control flow revolves around main and macro-controlled OpenMP directives such as none. That structure lets companion translation units reuse the same loop body or verification logic while swapping schedules, transforms, or offload wrappers.

## Dependencies
Direct includes are `"matrix-helper.h"`. Listed local includes are `matrix-helper.h`. Within the listed subset it is consumed by `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-no-directive-1.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-no-directive-unroll-full-1.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-omp-distribute-parallel-for-1.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-omp-for-1.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-omp-parallel-for-1.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-omp-parallel-masked-taskloop-1.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-omp-parallel-masked-taskloop-simd-1.c`, and `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-omp-target-parallel-for-1.c`.

## Integration Points
No `dg-*` metadata is embedded in the file, so it relies on default testsuite compilation rules. Integration points for the compiler/runtime path are local helper includes `matrix-helper.h` and reuse by listed companions `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-no-directive-1.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-no-directive-unroll-full-1.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-omp-distribute-parallel-for-1.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-omp-for-1.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-omp-parallel-for-1.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-omp-parallel-masked-taskloop-1.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-omp-parallel-masked-taskloop-simd-1.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-omp-target-parallel-for-1.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-omp-target-teams-distribute-parallel-for-1.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-omp-taskloop-1.c`, `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-omp-teams-distribute-parallel-for-1.c`, and `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/matrix-simd-1.c`. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
The matrix kernels are strong semantic smoke tests for transformation passes: wrong tiling, unrolling, mapping, or worksharing should show up as numeric mismatches.

## Test/Build Signals
The primary signal is return-code based validation. File-local evidence comes from return-code based validation, while the surrounding harness interprets none to decide whether the case should run, only link, or only compile.
