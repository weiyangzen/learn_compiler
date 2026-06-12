# Research: sources/gcc/libgomp/testsuite/libgomp.c/omp-nested-1.c

## Purpose
Self-checking libgomp testsuite case for parallel-team creation and clause semantics. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- Primary directives: `#pragma omp parallel for num_threads(2) shared (i)`, `#pragma omp parallel num_threads(1) shared (i)`, `#pragma omp atomic`.

## Control Flow
- Top-level function definitions in source order: `foo`, `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- Helper routines isolate the construct being tested so the final oracle can compare the post-region state against a simple expected value sequence.
- OpenMP execution path: `#pragma omp parallel for num_threads(2) shared (i)` -> `#pragma omp parallel num_threads(1) shared (i)` -> `#pragma omp atomic`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- DejaGnu harness directives constrain execution/build mode: `// { dg-do run }`.

## Integration Points
- libgomp-facing coverage: combined parallel loop lowering and synchronization; team creation, data-sharing clauses, and barrier behavior; atomic update or read/modify/write semantics; worksharing loop scheduling and iteration coverage.

## Risks
- The file is intentionally small, which makes it good at catching regressions but also means hidden assumptions about thread count, optimization, or default runtime settings can invalidate the oracle.

## Test/Build Signals
- Harness directives present: `// { dg-do run }`.
- The runtime oracle is embedded in `foo`, `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp parallel for num_threads(2) shared (i)`, `#pragma omp parallel num_threads(1) shared (i)`, `#pragma omp atomic`.
