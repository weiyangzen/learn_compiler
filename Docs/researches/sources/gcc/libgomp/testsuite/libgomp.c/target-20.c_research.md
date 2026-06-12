# Research: sources/gcc/libgomp/testsuite/libgomp.c/target-20.c

## Purpose
Self-checking libgomp testsuite case for offload mapping and device-visible state transitions. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- Primary directives: `#pragma omp declare target`, `#pragma omp end declare target`, `#pragma omp target enter data map(to: var1, var2, X[:N]) map(alloc: sum)`, `#pragma omp target exit data map(delete: D[:N])`, `#pragma omp target exit data map(from: var1)`, `#pragma omp target exit data map(from: var2) map(release: X[:N], sum)`, `#pragma omp target exit data map(from: p[:0])`, `#pragma omp target data map(from: X, Y, Z)`.
- State carriers in the test body: arrays/buffers `D`, `X`, `p`, `Y`; top-level state `int sum;`; `int var1 = 1;`; `int var2 = 2;`; `int D[N];`.

## Control Flow
- Top-level function definitions in source order: `enter_data`, `exit_data_0`, `exit_data_1`, `exit_data_2`, `exit_data_3`, `test_nested`, `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- Helper routines isolate the construct being tested so the final oracle can compare the post-region state against a simple expected value sequence.
- OpenMP execution path: `#pragma omp declare target` -> `#pragma omp end declare target` -> `#pragma omp target enter data map(to: var1, var2, X[:N]) map(alloc: sum)` -> `#pragma omp target exit data map(delete: D[:N])` -> `#pragma omp target exit data map(from: var1)` -> `#pragma omp target exit data map(from: var2) map(release: X[:N], sum)`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Headers: `<stdlib.h>`, `<assert.h>`.
- DejaGnu harness directives constrain execution/build mode: `/* { dg-require-effective-target offload_device_nonshared_as } */`; `/* { dg-additional-options -Wno-deprecated-openmp } */`.

## Integration Points
- libgomp-facing coverage: target data lifetime and partial mapping updates; target data teardown and map-type correctness; target offload execution and mapping behavior.
- Target gating matters here: the file is only meaningful when the requested runtime or ISA feature is available.

## Risks
- Offload results can vary with plugin availability, host fallback, and map-type support; this file is sensitive to device/runtime feature gaps.
- Extra compile options are part of the reproducer, so a toolchain change that ignores or reinterprets them can mask the original regression.

## Test/Build Signals
- Harness directives present: `/* { dg-require-effective-target offload_device_nonshared_as } */`; `/* { dg-additional-options -Wno-deprecated-openmp } */`.
- The runtime oracle is embedded in `enter_data`, `exit_data_0`, `exit_data_1`, `exit_data_2`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp declare target`, `#pragma omp end declare target`, `#pragma omp target enter data map(to: var1, var2, X[:N]) map(alloc: sum)`, `#pragma omp target exit data map(delete: D[:N])`, `#pragma omp target exit data map(from: var1)`, `#pragma omp target exit data map(from: var2) map(release: X[:N], sum)`, `#pragma omp target exit data map(from: p[:0])`, `#pragma omp target data map(from: X, Y, Z)`.
