# Research: sources/gcc/libgomp/testsuite/libgomp.c/target-23.c

## Purpose
Self-checking libgomp testsuite case for offload mapping and device-visible state transitions. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- Primary directives: `#pragma omp target enter data map (to: s.s, s.u, s.u[0:5]) map (alloc: s.v[1:3])`, `#pragma omp target update to (s.s) to (s.u[0:2], s.v[1:3])`, `#pragma omp target map (alloc: s.s, s.v[1:3]) map (from: err)`, `#pragma omp target map (alloc: s.u[0:5])`, `#pragma omp target update from (s.s, s.u[0:5]) from (s.v[1:3])`, `#pragma omp target exit data map (release: s.s)`, `#pragma omp target exit data map (release: s.u[0:5])`, `#pragma omp target exit data map (delete: s.v[1:3])`.
- State carriers in the test body: structs `S`; arrays/buffers `v`, `u`; top-level state `struct S { int s; int *u; int v[5]; };`; `volatile int z;`.

## Control Flow
- Top-level function definitions in source order: `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- OpenMP execution path: `#pragma omp target enter data map (to: s.s, s.u, s.u[0:5]) map (alloc: s.v[1:3])` -> `#pragma omp target update to (s.s) to (s.u[0:2], s.v[1:3])` -> `#pragma omp target map (alloc: s.s, s.v[1:3]) map (from: err)` -> `#pragma omp target map (alloc: s.u[0:5])` -> `#pragma omp target update from (s.s, s.u[0:5]) from (s.v[1:3])` -> `#pragma omp target exit data map (release: s.s)`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Execution still depends on the DejaGnu/libgomp harness even when no explicit `dg-*` directive appears in the source text.

## Integration Points
- libgomp-facing coverage: target data lifetime and partial mapping updates; target data teardown and map-type correctness; synchronization of mapped host/device state; target offload execution and mapping behavior.

## Risks
- Offload results can vary with plugin availability, host fallback, and map-type support; this file is sensitive to device/runtime feature gaps.

## Test/Build Signals
- No explicit `dg-*` comment is present in the snippet, so the default testsuite driver behavior is part of the build contract.
- The runtime oracle is embedded in `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp target enter data map (to: s.s, s.u, s.u[0:5]) map (alloc: s.v[1:3])`, `#pragma omp target update to (s.s) to (s.u[0:2], s.v[1:3])`, `#pragma omp target map (alloc: s.s, s.v[1:3]) map (from: err)`, `#pragma omp target map (alloc: s.u[0:5])`, `#pragma omp target update from (s.s, s.u[0:5]) from (s.v[1:3])`, `#pragma omp target exit data map (release: s.s)`, `#pragma omp target exit data map (release: s.u[0:5])`, `#pragma omp target exit data map (delete: s.v[1:3])`.
