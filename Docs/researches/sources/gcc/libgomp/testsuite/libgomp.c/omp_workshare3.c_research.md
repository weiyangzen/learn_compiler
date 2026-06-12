# Research: sources/gcc/libgomp/testsuite/libgomp.c/omp_workshare3.c

## Purpose
Self-checking libgomp testsuite case for parallel-team creation and clause semantics, worksharing loop coverage and scheduling assumptions. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- OpenMP runtime calls used directly: `omp_get_thread_num`.
- Primary directives: `#pragma omp parallel for shared(a,b,c,chunk) private(i,tid) schedule(static,chunk)`.
- State carriers in the test body: arrays/buffers `a`, `b`, `c`.
- Supporting library calls: `printf`.

## Control Flow
- OpenMP execution path: `#pragma omp parallel for shared(a,b,c,chunk) private(i,tid) schedule(static,chunk)`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Headers: `<omp.h>`, `<stdio.h>`.
- Runtime entry points: `omp_get_thread_num`.
- Library helpers: `printf`.
- DejaGnu harness directives constrain execution/build mode: `/* { dg-do compile } */`.

## Integration Points
- libgomp-facing coverage: combined parallel loop lowering and synchronization; team creation, data-sharing clauses, and barrier behavior; worksharing loop scheduling and iteration coverage; thread identity checks inside parallel regions.

## Risks
- The file is intentionally small, which makes it good at catching regressions but also means hidden assumptions about thread count, optimization, or default runtime settings can invalidate the oracle.

## Test/Build Signals
- Harness directives present: `/* { dg-do compile } */`.
- Key OpenMP directives under test: `#pragma omp parallel for shared(a,b,c,chunk) private(i,tid) schedule(static,chunk)`.
