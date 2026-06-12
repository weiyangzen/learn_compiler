# Research: sources/gcc/libgomp/testsuite/libgomp.c/target-18.c

## Purpose
Self-checking libgomp testsuite case for offload mapping and device-visible state transitions. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- Primary directives: `#pragma omp target data map(to:a)`, `#pragma omp target data use_device_ptr(p) map(from:err)`, `#pragma omp target is_device_ptr(p) private(i) map(from:err)`, `#pragma omp target data map(to:a)`, `#pragma omp target data use_device_addr(a) map(from:err)`, `#pragma omp target is_device_ptr(a) private(i) map(from:err)`, `#pragma omp target data map(to:b)`, `#pragma omp target data use_device_addr(b) map(from:err)`.
- State carriers in the test body: structs `S`; arrays/buffers `a`, `b`, `p`; top-level state `struct S { int e, f; };`.

## Control Flow
- Top-level function definitions in source order: `foo`, `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- Helper routines isolate the construct being tested so the final oracle can compare the post-region state against a simple expected value sequence.
- OpenMP execution path: `#pragma omp target data map(to:a)` -> `#pragma omp target data use_device_ptr(p) map(from:err)` -> `#pragma omp target is_device_ptr(p) private(i) map(from:err)` -> `#pragma omp target data map(to:a)` -> `#pragma omp target data use_device_addr(a) map(from:err)` -> `#pragma omp target is_device_ptr(a) private(i) map(from:err)`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Execution still depends on the DejaGnu/libgomp harness even when no explicit `dg-*` directive appears in the source text.

## Integration Points
- libgomp-facing coverage: target offload execution and mapping behavior.

## Risks
- Offload results can vary with plugin availability, host fallback, and map-type support; this file is sensitive to device/runtime feature gaps.

## Test/Build Signals
- No explicit `dg-*` comment is present in the snippet, so the default testsuite driver behavior is part of the build contract.
- The runtime oracle is embedded in `foo`, `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp target data map(to:a)`, `#pragma omp target data use_device_ptr(p) map(from:err)`, `#pragma omp target is_device_ptr(p) private(i) map(from:err)`, `#pragma omp target data map(to:a)`, `#pragma omp target data use_device_addr(a) map(from:err)`, `#pragma omp target is_device_ptr(a) private(i) map(from:err)`, `#pragma omp target data map(to:b)`, `#pragma omp target data use_device_addr(b) map(from:err)`.
