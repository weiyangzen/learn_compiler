# Research: sources/gcc/libgomp/testsuite/libgomp.c/omp_workshare4.c

## Purpose
Self-checking libgomp testsuite case for parallel-team creation and clause semantics, worksharing loop coverage and scheduling assumptions. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- OpenMP runtime calls used directly: `omp_get_thread_num`.
- Primary directives: `#pragma omp parallel for shared(a,b,c,chunk) private(i,tid) schedule(static,chunk) firstprivate(first_time)`.
- State carriers in the test body: arrays/buffers `a`, `b`, `c`.
- Supporting library calls: `printf`.

## Control Flow
- OpenMP execution path: `#pragma omp parallel for shared(a,b,c,chunk) private(i,tid) schedule(static,chunk) firstprivate(first_time)`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Headers: `<omp.h>`, `<stdio.h>`.
- Runtime entry points: `omp_get_thread_num`.
- Library helpers: `printf`.
- Execution still depends on the DejaGnu/libgomp harness even when no explicit `dg-*` directive appears in the source text.

## Integration Points
- libgomp-facing coverage: combined parallel loop lowering and synchronization; team creation, data-sharing clauses, and barrier behavior; worksharing loop scheduling and iteration coverage; thread identity checks inside parallel regions.

## Risks
- The file is intentionally small, which makes it good at catching regressions but also means hidden assumptions about thread count, optimization, or default runtime settings can invalidate the oracle.

## Test/Build Signals
- No explicit `dg-*` comment is present in the snippet, so the default testsuite driver behavior is part of the build contract.
- Key OpenMP directives under test: `#pragma omp parallel for shared(a,b,c,chunk) private(i,tid) schedule(static,chunk) firstprivate(first_time)`.
