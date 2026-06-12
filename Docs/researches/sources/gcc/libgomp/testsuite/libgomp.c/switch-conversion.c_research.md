# Research: sources/gcc/libgomp/testsuite/libgomp.c/switch-conversion.c

## Purpose
Self-checking libgomp testsuite case for offload mapping and device-visible state transitions. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- Primary directives: `#pragma omp declare target`, `#pragma omp end declare target`, `#pragma omp target`.
- State carriers in the test body: arrays/buffers `n`.

## Control Flow
- Top-level function definitions in source order: `foo`, `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- Helper routines isolate the construct being tested so the final oracle can compare the post-region state against a simple expected value sequence.
- OpenMP execution path: `#pragma omp declare target` -> `#pragma omp end declare target` -> `#pragma omp target`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Headers: `<stdlib.h>`.
- DejaGnu harness directives constrain execution/build mode: `/* { dg-additional-options "-ftree-switch-conversion" } */`; `// { dg-additional-options "-Wno-deprecated-openmp" }`.

## Integration Points
- libgomp-facing coverage: target offload execution and mapping behavior.

## Risks
- Offload results can vary with plugin availability, host fallback, and map-type support; this file is sensitive to device/runtime feature gaps.
- Extra compile options are part of the reproducer, so a toolchain change that ignores or reinterprets them can mask the original regression.

## Test/Build Signals
- Harness directives present: `/* { dg-additional-options "-ftree-switch-conversion" } */`; `// { dg-additional-options "-Wno-deprecated-openmp" }`.
- The runtime oracle is embedded in `foo`, `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp declare target`, `#pragma omp end declare target`, `#pragma omp target`.
