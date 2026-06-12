# Research: sources/gcc/libgomp/testsuite/libgomp.c/omp-parallel-if.c

## Purpose
Self-checking libgomp testsuite case for parallel-team creation and clause semantics. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- OpenMP runtime calls used directly: `omp_get_num_threads`.
- Primary directives: `#pragma omp parallel if (foo () > 10) shared (A)`, `#pragma omp parallel if (foo () == 10) num_threads (3) shared (A)`, `#pragma omp parallel if (foo () == 10) num_threads (foo ()) shared (A)`.

## Control Flow
- Top-level function definitions in source order: `foo`, `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- Helper routines isolate the construct being tested so the final oracle can compare the post-region state against a simple expected value sequence.
- OpenMP execution path: `#pragma omp parallel if (foo () > 10) shared (A)` -> `#pragma omp parallel if (foo () == 10) num_threads (3) shared (A)` -> `#pragma omp parallel if (foo () == 10) num_threads (foo ()) shared (A)`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Headers: `<omp.h>`.
- Runtime entry points: `omp_get_num_threads`.
- Execution still depends on the DejaGnu/libgomp harness even when no explicit `dg-*` directive appears in the source text.

## Integration Points
- libgomp-facing coverage: team creation, data-sharing clauses, and barrier behavior; team-size checks inside parallel regions.

## Risks
- The file is intentionally small, which makes it good at catching regressions but also means hidden assumptions about thread count, optimization, or default runtime settings can invalidate the oracle.

## Test/Build Signals
- No explicit `dg-*` comment is present in the snippet, so the default testsuite driver behavior is part of the build contract.
- The runtime oracle is embedded in `foo`, `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp parallel if (foo () > 10) shared (A)`, `#pragma omp parallel if (foo () == 10) num_threads (3) shared (A)`, `#pragma omp parallel if (foo () == 10) num_threads (foo ()) shared (A)`.
