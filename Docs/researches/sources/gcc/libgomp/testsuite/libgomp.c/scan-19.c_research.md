# Research: sources/gcc/libgomp/testsuite/libgomp.c/scan-19.c

## Purpose
Self-checking libgomp testsuite case for inscan reductions and `#pragma omp scan` ordering, reduction privatization and final-value checks, parallel-team creation and clause semantics. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- Primary directives: `#pragma omp for simd reduction (inscan, +:r) lastprivate (conditional: z) firstprivate (x) private (y)`, `#pragma omp scan inclusive(r)`, `#pragma omp parallel`, `#pragma omp for simd reduction (inscan, +:s) firstprivate (x) private (y) lastprivate (z)`, `#pragma omp scan inclusive(s)`, `#pragma omp parallel for simd reduction (inscan, +:r) firstprivate (x) lastprivate (x) if (simd: 0)`, `#pragma omp scan inclusive(r)`, `#pragma omp parallel for simd simdlen (1) reduction (inscan, +:s) lastprivate (conditional: x, y)`.
- State carriers in the test body: arrays/buffers `a`, `b`; top-level state `int r, a[1024], b[1024], x, y, z;`.

## Control Flow
- Top-level function definitions in source order: `foo`, `bar`, `baz`, `qux`, `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- Helper routines isolate the construct being tested so the final oracle can compare the post-region state against a simple expected value sequence.
- OpenMP execution path: `#pragma omp for simd reduction (inscan, +:r) lastprivate (conditional: z) firstprivate (x) private (y)` -> `#pragma omp scan inclusive(r)` -> `#pragma omp parallel` -> `#pragma omp for simd reduction (inscan, +:s) firstprivate (x) private (y) lastprivate (z)` -> `#pragma omp scan inclusive(s)` -> `#pragma omp parallel for simd reduction (inscan, +:r) firstprivate (x) lastprivate (x) if (simd: 0)`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- DejaGnu harness directives constrain execution/build mode: `/* { dg-require-effective-target size32plus } */`; `/* { dg-additional-options "-O2 -fopenmp -fdump-tree-vect-details" } */`; `/* { dg-additional-options "-msse2" { target sse2_runtime } } */`; `/* { dg-additional-options "-mavx" { target avx_runtime } } */`; `/* { dg-final { scan-tree-dump-times "vectorized \[2-6] loops" 2 "vect" { target sse2_runtime } } } */`.

## Integration Points
- libgomp-facing coverage: combined parallel loop lowering and synchronization; team creation, data-sharing clauses, and barrier behavior; OpenMP scan / inscan-reduction ordering; reduction privatization and final combination rules; SIMD lowering, lane-private state, and clause handling.
- Target gating matters here: the file is only meaningful when the requested runtime or ISA feature is available.

## Risks
- SIMD tests are sensitive to vectorization legality, alignment assumptions, and lane-private variable handling across optimization levels.
- Scan tests are brittle against partial lowering bugs because prefix values must match every iteration, not just the final reduction result.
- Extra compile options are part of the reproducer, so a toolchain change that ignores or reinterprets them can mask the original regression.

## Test/Build Signals
- Harness directives present: `/* { dg-require-effective-target size32plus } */`; `/* { dg-additional-options "-O2 -fopenmp -fdump-tree-vect-details" } */`; `/* { dg-additional-options "-msse2" { target sse2_runtime } } */`; `/* { dg-additional-options "-mavx" { target avx_runtime } } */`; `/* { dg-final { scan-tree-dump-times "vectorized \[2-6] loops" 2 "vect" { target sse2_runtime } } } */`.
- The runtime oracle is embedded in `foo`, `bar`, `baz`, `qux`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp for simd reduction (inscan, +:r) lastprivate (conditional: z) firstprivate (x) private (y)`, `#pragma omp scan inclusive(r)`, `#pragma omp parallel`, `#pragma omp for simd reduction (inscan, +:s) firstprivate (x) private (y) lastprivate (z)`, `#pragma omp scan inclusive(s)`, `#pragma omp parallel for simd reduction (inscan, +:r) firstprivate (x) lastprivate (x) if (simd: 0)`, `#pragma omp scan inclusive(r)`, `#pragma omp parallel for simd simdlen (1) reduction (inscan, +:s) lastprivate (conditional: x, y)`.
