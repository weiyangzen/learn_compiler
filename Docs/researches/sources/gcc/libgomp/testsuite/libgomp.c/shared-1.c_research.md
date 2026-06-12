# Research: sources/gcc/libgomp/testsuite/libgomp.c/shared-1.c

## Purpose
Self-checking libgomp testsuite case for parallel-team creation and clause semantics, worksharing loop coverage and scheduling assumptions. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- OpenMP runtime calls used directly: `omp_get_num_threads`.
- Primary directives: `#pragma omp parallel shared (a, b, A) num_threads (5)`, `#pragma omp atomic`, `#pragma omp atomic`, `#pragma omp for private (j)`.
- State carriers in the test body: structs `Y`, `X`; arrays/buffers `l`, `b`, `A`.

## Control Flow
- Top-level function definitions in source order: `parallel`, `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- Helper routines isolate the construct being tested so the final oracle can compare the post-region state against a simple expected value sequence.
- OpenMP execution path: `#pragma omp parallel shared (a, b, A) num_threads (5)` -> `#pragma omp atomic` -> `#pragma omp atomic` -> `#pragma omp for private (j)`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Runtime entry points: `omp_get_num_threads`.
- Execution still depends on the DejaGnu/libgomp harness even when no explicit `dg-*` directive appears in the source text.

## Integration Points
- libgomp-facing coverage: team creation, data-sharing clauses, and barrier behavior; atomic update or read/modify/write semantics; worksharing loop scheduling and iteration coverage; team-size checks inside parallel regions.

## Risks
- The file is intentionally small, which makes it good at catching regressions but also means hidden assumptions about thread count, optimization, or default runtime settings can invalidate the oracle.

## Test/Build Signals
- No explicit `dg-*` comment is present in the snippet, so the default testsuite driver behavior is part of the build contract.
- The runtime oracle is embedded in `parallel`, `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp parallel shared (a, b, A) num_threads (5)`, `#pragma omp atomic`, `#pragma omp atomic`, `#pragma omp for private (j)`.
