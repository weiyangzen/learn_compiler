# Research: sources/gcc/libgomp/testsuite/libgomp.c/shared-2.c

## Purpose
Self-checking libgomp testsuite case for sections worksharing partitioning, parallel-team creation and clause semantics, worksharing loop coverage and scheduling assumptions. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- Primary directives: `#pragma omp parallel firstprivate (a,b) shared (bad) num_threads (5)`, `#pragma omp for lastprivate (LASTPRIV)`, `#pragma omp sections lastprivate (LASTPRIV_SEC)`, `#pragma omp section`, `#pragma omp section`.

## Control Flow
- Top-level function definitions in source order: `parallel`, `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- Helper routines isolate the construct being tested so the final oracle can compare the post-region state against a simple expected value sequence.
- OpenMP execution path: `#pragma omp parallel firstprivate (a,b) shared (bad) num_threads (5)` -> `#pragma omp for lastprivate (LASTPRIV)` -> `#pragma omp sections lastprivate (LASTPRIV_SEC)` -> `#pragma omp section` -> `#pragma omp section`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Headers: `<stdio.h>`, `<omp.h>`.
- Execution still depends on the DejaGnu/libgomp harness even when no explicit `dg-*` directive appears in the source text.

## Integration Points
- libgomp-facing coverage: team creation, data-sharing clauses, and barrier behavior; sections worksharing and single-execution partitioning; worksharing loop scheduling and iteration coverage.

## Risks
- The file is intentionally small, which makes it good at catching regressions but also means hidden assumptions about thread count, optimization, or default runtime settings can invalidate the oracle.

## Test/Build Signals
- No explicit `dg-*` comment is present in the snippet, so the default testsuite driver behavior is part of the build contract.
- The runtime oracle is embedded in `parallel`, `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp parallel firstprivate (a,b) shared (bad) num_threads (5)`, `#pragma omp for lastprivate (LASTPRIV)`, `#pragma omp sections lastprivate (LASTPRIV_SEC)`, `#pragma omp section`, `#pragma omp section`.
