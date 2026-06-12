# Research: sources/gcc/libgomp/testsuite/libgomp.c/nqueens-1.c

## Purpose
Self-checking libgomp testsuite case for recursive task spawning with a threadprivate solution counter, reduction privatization and final-value checks, single-region winner selection and barrier behavior. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- OpenMP runtime calls used directly: `omp_get_wtime`.
- Primary directives: `#pragma omp threadprivate (cnt)`, `#pragma omp task`, `#pragma omp parallel`, `#pragma omp parallel reduction (+:tempcnt)`, `#pragma omp single`.
- State carriers in the test body: arrays/buffers `b`, `argv`; top-level state `int cnt;`.
- Supporting library calls: `memcpy`, `strtoul`, `fprintf`, `printf`.

## Control Flow
- Top-level function definitions in source order: `nqueens`, `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- Helper routines isolate the construct being tested so the final oracle can compare the post-region state against a simple expected value sequence.
- OpenMP execution path: `#pragma omp threadprivate (cnt)` -> `#pragma omp task` -> `#pragma omp parallel` -> `#pragma omp parallel reduction (+:tempcnt)` -> `#pragma omp single`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Headers: `<omp.h>`, `<stdio.h>`, `<string.h>`, `<stdlib.h>`.
- Runtime entry points: `omp_get_wtime`.
- Library helpers: `memcpy`, `strtoul`, `fprintf`, `printf`.
- DejaGnu harness directives constrain execution/build mode: `/* { dg-do run } */`; `/* { dg-require-effective-target tls_runtime } */`.

## Integration Points
- libgomp-facing coverage: team creation, data-sharing clauses, and barrier behavior; task creation, dependency ordering, or priority semantics; reduction privatization and final combination rules; single-region winner selection and implied synchronization; timing only for comparison output rather than correctness.
- Target gating matters here: the file is only meaningful when the requested runtime or ISA feature is available.
- The source touches thread-local storage support through `#pragma omp threadprivate`, so correct TLS lowering is part of the integration surface.

## Risks
- Task-based checks are exposed to scheduler timing and dependency resolution bugs, especially when correctness relies on a precise completion order.
- The oracle depends on exact OpenMP synchronization semantics, so removing an implicit barrier or changing winner selection would silently break the expectation.

## Test/Build Signals
- Harness directives present: `/* { dg-do run } */`; `/* { dg-require-effective-target tls_runtime } */`.
- The runtime oracle is embedded in `nqueens`, `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp threadprivate (cnt)`, `#pragma omp task`, `#pragma omp parallel`, `#pragma omp parallel reduction (+:tempcnt)`, `#pragma omp single`.
