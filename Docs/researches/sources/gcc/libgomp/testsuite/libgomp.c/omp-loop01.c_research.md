# Research: sources/gcc/libgomp/testsuite/libgomp.c/omp-loop01.c

## Purpose
Self-checking libgomp testsuite case for parallel-team creation and clause semantics, worksharing loop coverage and scheduling assumptions. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- Primary directives: `#pragma omp parallel shared(a,b,N1,N2,step) private(i)`, `#pragma omp for`, `#pragma omp parallel shared(a,b,N1,N2,step) private(i)`, `#pragma omp for`, `#pragma omp parallel shared(a,b,N1,N2,step) private(i)`, `#pragma omp for`, `#pragma omp parallel shared(a,b,N1,N2,step) private(i)`, `#pragma omp for`.
- State carriers in the test body: arrays/buffers `a`, `b`.
- Supporting library calls: `printf`, `memset`.

## Control Flow
- Top-level function definitions in source order: `main1`, `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- Helper routines isolate the construct being tested so the final oracle can compare the post-region state against a simple expected value sequence.
- OpenMP execution path: `#pragma omp parallel shared(a,b,N1,N2,step) private(i)` -> `#pragma omp for` -> `#pragma omp parallel shared(a,b,N1,N2,step) private(i)` -> `#pragma omp for` -> `#pragma omp parallel shared(a,b,N1,N2,step) private(i)` -> `#pragma omp for`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Headers: `<stdlib.h>`, `<stdio.h>`, `<string.h>`, `<omp.h>`.
- Library helpers: `printf`, `memset`.
- Execution still depends on the DejaGnu/libgomp harness even when no explicit `dg-*` directive appears in the source text.

## Integration Points
- libgomp-facing coverage: team creation, data-sharing clauses, and barrier behavior; worksharing loop scheduling and iteration coverage.

## Risks
- The file is intentionally small, which makes it good at catching regressions but also means hidden assumptions about thread count, optimization, or default runtime settings can invalidate the oracle.

## Test/Build Signals
- No explicit `dg-*` comment is present in the snippet, so the default testsuite driver behavior is part of the build contract.
- The runtime oracle is embedded in `main1`, `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp parallel shared(a,b,N1,N2,step) private(i)`, `#pragma omp for`, `#pragma omp parallel shared(a,b,N1,N2,step) private(i)`, `#pragma omp for`, `#pragma omp parallel shared(a,b,N1,N2,step) private(i)`, `#pragma omp for`, `#pragma omp parallel shared(a,b,N1,N2,step) private(i)`, `#pragma omp for`.
