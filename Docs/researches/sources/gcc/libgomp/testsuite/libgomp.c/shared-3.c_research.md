# Research: sources/gcc/libgomp/testsuite/libgomp.c/shared-3.c

## Purpose
Self-checking libgomp testsuite case for parallel-team creation and clause semantics. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- Primary directives: `#pragma omp parallel`.

## Control Flow
- Top-level function definitions in source order: `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- OpenMP execution path: `#pragma omp parallel`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- DejaGnu harness directives constrain execution/build mode: `/* { dg-do run } */`.

## Integration Points
- libgomp-facing coverage: team creation, data-sharing clauses, and barrier behavior.

## Risks
- The file is intentionally small, which makes it good at catching regressions but also means hidden assumptions about thread count, optimization, or default runtime settings can invalidate the oracle.

## Test/Build Signals
- Harness directives present: `/* { dg-do run } */`.
- The runtime oracle is embedded in `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp parallel`.
