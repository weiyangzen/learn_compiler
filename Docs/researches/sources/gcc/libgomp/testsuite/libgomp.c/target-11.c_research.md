# Research: sources/gcc/libgomp/testsuite/libgomp.c/target-11.c

## Purpose
Self-checking libgomp testsuite case for offload mapping and device-visible state transitions. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- Primary directives: `#pragma omp target data map(alloc: p[0:N])`, `#pragma omp target map(always to:p[10:4]) map(tofrom: ok)`, `#pragma omp target map(always from:p[7:9])`, `#pragma omp target data map(tofrom: aa) map(to: bb) map(from: cc, dd)`, `#pragma omp target map(always to: dd)`, `#pragma omp target map(tofrom: aa) map(always to: bb) map(always from: cc) map(to: dd) map(from: ok)`, `#pragma omp target map(from: cc) map(always to: dd) map(from: ok)`.
- State carriers in the test body: arrays/buffers `p`, `array`.

## Control Flow
- Top-level function definitions in source order: `test_array_section`, `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- Helper routines isolate the construct being tested so the final oracle can compare the post-region state against a simple expected value sequence.
- OpenMP execution path: `#pragma omp target data map(alloc: p[0:N])` -> `#pragma omp target map(always to:p[10:4]) map(tofrom: ok)` -> `#pragma omp target map(always from:p[7:9])` -> `#pragma omp target data map(tofrom: aa) map(to: bb) map(from: cc, dd)` -> `#pragma omp target map(always to: dd)` -> `#pragma omp target map(tofrom: aa) map(always to: bb) map(always from: cc) map(to: dd) map(from: ok)`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Headers: `<stdlib.h>`, `<assert.h>`.
- DejaGnu harness directives constrain execution/build mode: `/* { dg-require-effective-target offload_device_nonshared_as } */`.

## Integration Points
- libgomp-facing coverage: target offload execution and mapping behavior.
- Target gating matters here: the file is only meaningful when the requested runtime or ISA feature is available.

## Risks
- Offload results can vary with plugin availability, host fallback, and map-type support; this file is sensitive to device/runtime feature gaps.

## Test/Build Signals
- Harness directives present: `/* { dg-require-effective-target offload_device_nonshared_as } */`.
- The runtime oracle is embedded in `test_array_section`, `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp target data map(alloc: p[0:N])`, `#pragma omp target map(always to:p[10:4]) map(tofrom: ok)`, `#pragma omp target map(always from:p[7:9])`, `#pragma omp target data map(tofrom: aa) map(to: bb) map(from: cc, dd)`, `#pragma omp target map(always to: dd)`, `#pragma omp target map(tofrom: aa) map(always to: bb) map(always from: cc) map(to: dd) map(from: ok)`, `#pragma omp target map(from: cc) map(always to: dd) map(from: ok)`.
