# Research: sources/gcc/libgomp/testsuite/libgomp.c/omp_target_is_present.c

## Purpose
Self-checking libgomp testsuite case for offload mapping and device-visible state transitions. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- OpenMP runtime calls used directly: `omp_get_mapped_ptr`, `omp_get_default_device`, `omp_get_num_devices`, `omp_target_is_present`, `omp_target_is_accessible`, `omp_target_alloc`, `omp_target_associate_ptr`, `omp_target_disassociate_ptr`, `omp_target_free`, `omp_set_default_device`.
- Primary directives: `#pragma omp declare target enter(gEnter) link(gLink) enter(gLocal)`, `#pragma omp target map(to: self_mapping) device(dev)`, `#pragma omp target enter data map(to: A) device(dev)`, `#pragma omp target enter data map(to: gEnter) device(dev)`, `#pragma omp target enter data map(to: gLink) device(dev)`, `#pragma omp target enter data map(to: gLocal) device(dev)`, `#pragma omp target exit data map(release: A) device(dev)`, `#pragma omp target exit data map(release: gLink) device(dev)`.
- State carriers in the test body: top-level state `int gEnter = 3, gLink = 4, gLocal = 5;`.
- Compiler builtins participate in the oracle: `__builtin_abort`.

## Control Flow
- Top-level function definitions in source order: `check_routines`, `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- Helper routines isolate the construct being tested so the final oracle can compare the post-region state against a simple expected value sequence.
- OpenMP execution path: `#pragma omp declare target enter(gEnter) link(gLink) enter(gLocal)` -> `#pragma omp target map(to: self_mapping) device(dev)` -> `#pragma omp target enter data map(to: A) device(dev)` -> `#pragma omp target enter data map(to: gEnter) device(dev)` -> `#pragma omp target enter data map(to: gLink) device(dev)` -> `#pragma omp target enter data map(to: gLocal) device(dev)`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Headers: `<omp.h>`.
- Runtime entry points: `omp_get_mapped_ptr`, `omp_get_default_device`, `omp_get_num_devices`, `omp_target_is_present`, `omp_target_is_accessible`, `omp_target_alloc`, `omp_target_associate_ptr`, `omp_target_disassociate_ptr`.
- DejaGnu harness directives constrain execution/build mode: `// { dg-do run }`.

## Integration Points
- libgomp-facing coverage: target data lifetime and partial mapping updates; target data teardown and map-type correctness; target offload execution and mapping behavior; target presence queries and device mapping visibility; device selection and offload routing.

## Risks
- Offload results can vary with plugin availability, host fallback, and map-type support; this file is sensitive to device/runtime feature gaps.

## Test/Build Signals
- Harness directives present: `// { dg-do run }`.
- The runtime oracle is embedded in `check_routines`, `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp declare target enter(gEnter) link(gLink) enter(gLocal)`, `#pragma omp target map(to: self_mapping) device(dev)`, `#pragma omp target enter data map(to: A) device(dev)`, `#pragma omp target enter data map(to: gEnter) device(dev)`, `#pragma omp target enter data map(to: gLink) device(dev)`, `#pragma omp target enter data map(to: gLocal) device(dev)`, `#pragma omp target exit data map(release: A) device(dev)`, `#pragma omp target exit data map(release: gLink) device(dev)`.
