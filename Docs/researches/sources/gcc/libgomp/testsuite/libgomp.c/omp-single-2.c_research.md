# Research: sources/gcc/libgomp/testsuite/libgomp.c/omp-single-2.c

## Purpose
Self-checking libgomp testsuite case for single-region winner selection and barrier behavior, parallel-team creation and clause semantics. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- Primary directives: `#pragma omp parallel private (i, x) shared (bad)`, `#pragma omp single copyprivate (i, x)`.
- State carriers in the test body: structs `X`.

## Control Flow
- Top-level function definitions in source order: `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- OpenMP execution path: `#pragma omp parallel private (i, x) shared (bad)` -> `#pragma omp single copyprivate (i, x)`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Headers: `<omp.h>`.
- Execution still depends on the DejaGnu/libgomp harness even when no explicit `dg-*` directive appears in the source text.

## Integration Points
- libgomp-facing coverage: team creation, data-sharing clauses, and barrier behavior; single-region winner selection and implied synchronization.

## Risks
- The oracle depends on exact OpenMP synchronization semantics, so removing an implicit barrier or changing winner selection would silently break the expectation.

## Test/Build Signals
- No explicit `dg-*` comment is present in the snippet, so the default testsuite driver behavior is part of the build contract.
- The runtime oracle is embedded in `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp parallel private (i, x) shared (bad)`, `#pragma omp single copyprivate (i, x)`.
