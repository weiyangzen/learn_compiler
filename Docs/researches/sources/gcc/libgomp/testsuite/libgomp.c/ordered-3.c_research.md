# Research: sources/gcc/libgomp/testsuite/libgomp.c/ordered-3.c

## Purpose
Self-checking libgomp testsuite case for ordered-region serialization rules, parallel-team creation and clause semantics. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- Primary directives: `#pragma omp parallel for ordered schedule (static, 1) num_threads (4) if (0)`, `#pragma omp ordered`, `#pragma omp parallel for ordered schedule (static, 1) num_threads (4) if (1)`, `#pragma omp ordered`, `#pragma omp parallel for ordered schedule (runtime) num_threads (4) if (0)`, `#pragma omp ordered`, `#pragma omp parallel for ordered schedule (runtime) num_threads (4) if (1)`, `#pragma omp ordered`.
- State carriers in the test body: top-level state `int cnt;`.

## Control Flow
- Top-level function definitions in source order: `check`, `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- Helper routines isolate the construct being tested so the final oracle can compare the post-region state against a simple expected value sequence.
- OpenMP execution path: `#pragma omp parallel for ordered schedule (static, 1) num_threads (4) if (0)` -> `#pragma omp ordered` -> `#pragma omp parallel for ordered schedule (static, 1) num_threads (4) if (1)` -> `#pragma omp ordered` -> `#pragma omp parallel for ordered schedule (runtime) num_threads (4) if (0)` -> `#pragma omp ordered`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Headers: `<stdlib.h>`.
- Execution still depends on the DejaGnu/libgomp harness even when no explicit `dg-*` directive appears in the source text.

## Integration Points
- libgomp-facing coverage: combined parallel loop lowering and synchronization; team creation, data-sharing clauses, and barrier behavior; ordered region serialization within loop iterations; worksharing loop scheduling and iteration coverage.

## Risks
- The oracle depends on exact OpenMP synchronization semantics, so removing an implicit barrier or changing winner selection would silently break the expectation.

## Test/Build Signals
- No explicit `dg-*` comment is present in the snippet, so the default testsuite driver behavior is part of the build contract.
- The runtime oracle is embedded in `check`, `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp parallel for ordered schedule (static, 1) num_threads (4) if (0)`, `#pragma omp ordered`, `#pragma omp parallel for ordered schedule (static, 1) num_threads (4) if (1)`, `#pragma omp ordered`, `#pragma omp parallel for ordered schedule (runtime) num_threads (4) if (0)`, `#pragma omp ordered`, `#pragma omp parallel for ordered schedule (runtime) num_threads (4) if (1)`, `#pragma omp ordered`.
