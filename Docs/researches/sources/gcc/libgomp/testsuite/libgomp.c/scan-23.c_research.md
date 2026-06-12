# Research: sources/gcc/libgomp/testsuite/libgomp.c/scan-23.c

## Purpose
Self-checking libgomp testsuite case for inscan reductions and `#pragma omp scan` ordering, reduction privatization and final-value checks, parallel-team creation and clause semantics. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- Primary directives: `#pragma omp for reduction (inscan, +:r) lastprivate (conditional: z) firstprivate (x) private (y)`, `#pragma omp scan inclusive(r)`, `#pragma omp parallel`, `#pragma omp for reduction (inscan, +:s) firstprivate (x) private (y) lastprivate (z)`, `#pragma omp scan inclusive(s)`, `#pragma omp parallel for reduction (inscan, +:r) firstprivate (x) lastprivate (x)`, `#pragma omp scan inclusive(r)`, `#pragma omp parallel for reduction (inscan, +:s) lastprivate (conditional: x, y)`.
- State carriers in the test body: arrays/buffers `a`, `b`; top-level state `int r, a[1024], b[1024], x, y, z;`.

## Control Flow
- Top-level function definitions in source order: `foo`, `bar`, `baz`, `qux`, `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- Helper routines isolate the construct being tested so the final oracle can compare the post-region state against a simple expected value sequence.
- OpenMP execution path: `#pragma omp for reduction (inscan, +:r) lastprivate (conditional: z) firstprivate (x) private (y)` -> `#pragma omp scan inclusive(r)` -> `#pragma omp parallel` -> `#pragma omp for reduction (inscan, +:s) firstprivate (x) private (y) lastprivate (z)` -> `#pragma omp scan inclusive(s)` -> `#pragma omp parallel for reduction (inscan, +:r) firstprivate (x) lastprivate (x)`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- DejaGnu harness directives constrain execution/build mode: `/* { dg-require-effective-target size32plus } */`.

## Integration Points
- libgomp-facing coverage: combined parallel loop lowering and synchronization; team creation, data-sharing clauses, and barrier behavior; OpenMP scan / inscan-reduction ordering; reduction privatization and final combination rules; worksharing loop scheduling and iteration coverage.
- Target gating matters here: the file is only meaningful when the requested runtime or ISA feature is available.

## Risks
- Scan tests are brittle against partial lowering bugs because prefix values must match every iteration, not just the final reduction result.

## Test/Build Signals
- Harness directives present: `/* { dg-require-effective-target size32plus } */`.
- The runtime oracle is embedded in `foo`, `bar`, `baz`, `qux`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp for reduction (inscan, +:r) lastprivate (conditional: z) firstprivate (x) private (y)`, `#pragma omp scan inclusive(r)`, `#pragma omp parallel`, `#pragma omp for reduction (inscan, +:s) firstprivate (x) private (y) lastprivate (z)`, `#pragma omp scan inclusive(s)`, `#pragma omp parallel for reduction (inscan, +:r) firstprivate (x) lastprivate (x)`, `#pragma omp scan inclusive(r)`, `#pragma omp parallel for reduction (inscan, +:s) lastprivate (conditional: x, y)`.
