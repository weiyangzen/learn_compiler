# Research: sources/gcc/libgomp/testsuite/libgomp.c/reverse-offload-sm30.c

## Purpose
Self-checking libgomp testsuite case for offload mapping and device-visible state transitions. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- Primary directives: `#pragma omp requires reverse_offload`, `#pragma omp target`.

## Control Flow
- Top-level function definitions in source order: `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- OpenMP execution path: `#pragma omp requires reverse_offload` -> `#pragma omp target`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- DejaGnu harness directives constrain execution/build mode: `/* { dg-do link { target { offload_target_nvptx } } } */`; `/* { dg-additional-options "-foffload-options=nvptx-none=-march=sm_30 -foffload-options=nvptx-none=-mptx=_" } */`; `/* { dg-warning "'omp requires reverse_offload' requires at least 'sm_35' for '-foffload-options=nvptx-none=-march=' - disabling offload-code generation for this device type" "" { target *-*-* } 0 } */`.

## Integration Points
- libgomp-facing coverage: target offload execution and mapping behavior.

## Risks
- Offload results can vary with plugin availability, host fallback, and map-type support; this file is sensitive to device/runtime feature gaps.
- Extra compile options are part of the reproducer, so a toolchain change that ignores or reinterprets them can mask the original regression.

## Test/Build Signals
- Harness directives present: `/* { dg-do link { target { offload_target_nvptx } } } */`; `/* { dg-additional-options "-foffload-options=nvptx-none=-march=sm_30 -foffload-options=nvptx-none=-mptx=_" } */`; `/* { dg-warning "'omp requires reverse_offload' requires at least 'sm_35' for '-foffload-options=nvptx-none=-march=' - disabling offload-code generation for this device type" "" { target *-*-* } 0 } */`.
- OpenMP `requires` clauses further narrow valid execution environments: `#pragma omp requires reverse_offload`.
- The runtime oracle is embedded in `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp requires reverse_offload`, `#pragma omp target`.
