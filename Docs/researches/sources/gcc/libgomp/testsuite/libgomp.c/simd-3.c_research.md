# Research: sources/gcc/libgomp/testsuite/libgomp.c/simd-3.c

## Purpose
Self-checking libgomp testsuite case for SIMD clause lowering and vector-lane state management, reduction privatization and final-value checks. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- Primary directives: `#pragma omp simd aligned(a, b, p : 32) linear(k: m + 1) reduction(+:s) lastprivate (t2)`, `#pragma omp simd aligned(a, b, p : 32) linear(k: m + 1) reduction(+:s2) lastprivate (t, u, u2, u3)`, `#pragma omp simd aligned(a, b, p : 32) linear(k: m + 1) reduction(+:s) lastprivate (t2)`, `#pragma omp simd aligned(a, b, p : 32) linear(k: m + 1) reduction(+:s2) lastprivate (t, u, u2, u3)`.
- State carriers in the test body: arrays/buffers `a`, `b`, `c`, `p`; top-level state `int k, m;`; `__UINTPTR_TYPE__ u, u2, u3;`.

## Control Flow
- Top-level function definitions in source order: `foo`, `bar`, `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- Helper routines isolate the construct being tested so the final oracle can compare the post-region state against a simple expected value sequence.
- OpenMP execution path: `#pragma omp simd aligned(a, b, p : 32) linear(k: m + 1) reduction(+:s) lastprivate (t2)` -> `#pragma omp simd aligned(a, b, p : 32) linear(k: m + 1) reduction(+:s2) lastprivate (t, u, u2, u3)` -> `#pragma omp simd aligned(a, b, p : 32) linear(k: m + 1) reduction(+:s) lastprivate (t2)` -> `#pragma omp simd aligned(a, b, p : 32) linear(k: m + 1) reduction(+:s2) lastprivate (t, u, u2, u3)`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- DejaGnu harness directives constrain execution/build mode: `/* { dg-do run } */`; `/* { dg-additional-options "-msse2" { target sse2_runtime } } */`; `/* { dg-additional-options "-mavx" { target avx_runtime } } */`.

## Integration Points
- libgomp-facing coverage: reduction privatization and final combination rules; SIMD lowering, lane-private state, and clause handling.

## Risks
- SIMD tests are sensitive to vectorization legality, alignment assumptions, and lane-private variable handling across optimization levels.
- Extra compile options are part of the reproducer, so a toolchain change that ignores or reinterprets them can mask the original regression.

## Test/Build Signals
- Harness directives present: `/* { dg-do run } */`; `/* { dg-additional-options "-msse2" { target sse2_runtime } } */`; `/* { dg-additional-options "-mavx" { target avx_runtime } } */`.
- The runtime oracle is embedded in `foo`, `bar`, `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp simd aligned(a, b, p : 32) linear(k: m + 1) reduction(+:s) lastprivate (t2)`, `#pragma omp simd aligned(a, b, p : 32) linear(k: m + 1) reduction(+:s2) lastprivate (t, u, u2, u3)`, `#pragma omp simd aligned(a, b, p : 32) linear(k: m + 1) reduction(+:s) lastprivate (t2)`, `#pragma omp simd aligned(a, b, p : 32) linear(k: m + 1) reduction(+:s2) lastprivate (t, u, u2, u3)`.
