# Research: sources/gcc/libgomp/testsuite/libgomp.c/ordered-5.c

## Purpose
Self-checking libgomp testsuite case for ordered-region serialization rules, parallel-team creation and clause semantics. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- Primary directives: `#pragma omp parallel for simd ordered`, `#pragma omp ordered threads simd`.
- State carriers in the test body: arrays/buffers `a`; top-level state `int a[1024], b = -1;`.

## Control Flow
- Top-level function definitions in source order: `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- OpenMP execution path: `#pragma omp parallel for simd ordered` -> `#pragma omp ordered threads simd`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- DejaGnu harness directives constrain execution/build mode: `/* { dg-do run } */`; `/* { dg-additional-options "-msse2" { target sse2_runtime } } */`; `/* { dg-additional-options "-mavx" { target avx_runtime } } */`.

## Integration Points
- libgomp-facing coverage: combined parallel loop lowering and synchronization; team creation, data-sharing clauses, and barrier behavior; SIMD lowering, lane-private state, and clause handling; ordered region serialization within loop iterations; worksharing loop scheduling and iteration coverage.

## Risks
- The oracle depends on exact OpenMP synchronization semantics, so removing an implicit barrier or changing winner selection would silently break the expectation.
- SIMD tests are sensitive to vectorization legality, alignment assumptions, and lane-private variable handling across optimization levels.
- Extra compile options are part of the reproducer, so a toolchain change that ignores or reinterprets them can mask the original regression.

## Test/Build Signals
- Harness directives present: `/* { dg-do run } */`; `/* { dg-additional-options "-msse2" { target sse2_runtime } } */`; `/* { dg-additional-options "-mavx" { target avx_runtime } } */`.
- The runtime oracle is embedded in `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp parallel for simd ordered`, `#pragma omp ordered threads simd`.
