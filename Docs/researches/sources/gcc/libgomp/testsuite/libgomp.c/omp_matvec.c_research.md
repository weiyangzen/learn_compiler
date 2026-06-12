# Research: sources/gcc/libgomp/testsuite/libgomp.c/omp_matvec.c

## Purpose
Self-checking libgomp testsuite case for parallel-team creation and clause semantics, worksharing loop coverage and scheduling assumptions. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- OpenMP runtime calls used directly: `omp_get_thread_num`.
- Primary directives: `#pragma omp parallel shared(A,b,c,total) private(tid,i)`, `#pragma omp for private(j)`, `#pragma omp critical`.
- State carriers in the test body: arrays/buffers `A`, `b`, `c`.
- Supporting library calls: `printf`.

## Control Flow
- Top-level function definitions in source order: `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- OpenMP execution path: `#pragma omp parallel shared(A,b,c,total) private(tid,i)` -> `#pragma omp for private(j)` -> `#pragma omp critical`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Headers: `<omp.h>`, `<stdio.h>`.
- Runtime entry points: `omp_get_thread_num`.
- Library helpers: `printf`.
- Execution still depends on the DejaGnu/libgomp harness even when no explicit `dg-*` directive appears in the source text.

## Integration Points
- libgomp-facing coverage: team creation, data-sharing clauses, and barrier behavior; mutual exclusion around shared updates; worksharing loop scheduling and iteration coverage; thread identity checks inside parallel regions.

## Risks
- The file is intentionally small, which makes it good at catching regressions but also means hidden assumptions about thread count, optimization, or default runtime settings can invalidate the oracle.

## Test/Build Signals
- No explicit `dg-*` comment is present in the snippet, so the default testsuite driver behavior is part of the build contract.
- The runtime oracle is embedded in `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp parallel shared(A,b,c,total) private(tid,i)`, `#pragma omp for private(j)`, `#pragma omp critical`.
