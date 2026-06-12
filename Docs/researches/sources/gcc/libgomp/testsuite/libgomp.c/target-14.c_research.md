# Research: sources/gcc/libgomp/testsuite/libgomp.c/target-14.c

## Purpose
Self-checking libgomp testsuite case for offload mapping and device-visible state transitions. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- OpenMP runtime calls used directly: `omp_get_default_device`, `omp_get_initial_device`, `omp_get_num_devices`, `omp_target_alloc`, `omp_target_free`.
- Primary directives: `#pragma omp target is_device_ptr (p) if (d >= 0) device (d >= 0 ? d : 0)`, `#pragma omp target is_device_ptr (p) if (d >= 0) device (d >= 0 ? d : 0) map(from:err)`.
- State carriers in the test body: arrays/buffers `q`.

## Control Flow
- Top-level function definitions in source order: `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- OpenMP execution path: `#pragma omp target is_device_ptr (p) if (d >= 0) device (d >= 0 ? d : 0)` -> `#pragma omp target is_device_ptr (p) if (d >= 0) device (d >= 0 ? d : 0) map(from:err)`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Headers: `<omp.h>`, `<stdlib.h>`.
- Runtime entry points: `omp_get_default_device`, `omp_get_initial_device`, `omp_get_num_devices`, `omp_target_alloc`, `omp_target_free`.
- Execution still depends on the DejaGnu/libgomp harness even when no explicit `dg-*` directive appears in the source text.

## Integration Points
- libgomp-facing coverage: target offload execution and mapping behavior.

## Risks
- Offload results can vary with plugin availability, host fallback, and map-type support; this file is sensitive to device/runtime feature gaps.

## Test/Build Signals
- No explicit `dg-*` comment is present in the snippet, so the default testsuite driver behavior is part of the build contract.
- The runtime oracle is embedded in `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp target is_device_ptr (p) if (d >= 0) device (d >= 0 ? d : 0)`, `#pragma omp target is_device_ptr (p) if (d >= 0) device (d >= 0 ? d : 0) map(from:err)`.
