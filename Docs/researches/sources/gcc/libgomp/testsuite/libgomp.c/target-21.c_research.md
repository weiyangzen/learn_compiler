# Research: sources/gcc/libgomp/testsuite/libgomp.c/target-21.c

## Purpose
Self-checking libgomp testsuite case for offload mapping and device-visible state transitions. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- Primary directives: `#pragma omp target map (to:s.v.b, s.u, s.x[0:z + 2]) map (tofrom:s.y[3:3]) map (from: s.w, s.z[z + 1:z + 3], err)`, `#pragma omp target data map (tofrom: s)`, `#pragma omp target map (always to: s.w, s.x[1], err) map (alloc:s.u, s.v.b, s.z[z:z + 1])`, `#pragma omp target data map (from: s.w, s.x[0:2]) map (to: s.v.b, s.u)`, `#pragma omp target map (always to: s.w, s.x[0:2], err) map (alloc:s.u, s.v.b)`.
- State carriers in the test body: structs `T`, `S`; arrays/buffers `x`, `y`, `z`; top-level state `union U { int x; long long y; };`; `struct T { int a; union U b; int c; };`; `struct S { int s; int u; struct T v; int x[10]; union U w; int y[10]; int z[10]; };`; `volatile int z;`.

## Control Flow
- Top-level function definitions in source order: `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- OpenMP execution path: `#pragma omp target map (to:s.v.b, s.u, s.x[0:z + 2]) map (tofrom:s.y[3:3]) map (from: s.w, s.z[z + 1:z + 3], err)` -> `#pragma omp target data map (tofrom: s)` -> `#pragma omp target map (always to: s.w, s.x[1], err) map (alloc:s.u, s.v.b, s.z[z:z + 1])` -> `#pragma omp target data map (from: s.w, s.x[0:2]) map (to: s.v.b, s.u)` -> `#pragma omp target map (always to: s.w, s.x[0:2], err) map (alloc:s.u, s.v.b)`.
- Failure handling is immediate: mismatches call `abort`, emit a diagnostic before aborting, or return a nonzero status so the testsuite can flag the regression without extra harness logic.

## Dependencies
- Execution still depends on the DejaGnu/libgomp harness even when no explicit `dg-*` directive appears in the source text.

## Integration Points
- libgomp-facing coverage: target offload execution and mapping behavior.

## Risks
- Offload results can vary with plugin availability, host fallback, and map-type support; this file is sensitive to device/runtime feature gaps.

## Test/Build Signals
- No explicit `dg-*` comment is present in the snippet, so the default testsuite driver behavior is part of the build contract.
- The runtime oracle is embedded in `main`, primarily through `abort`, diagnostic prints, or nonzero returns.
- Key OpenMP directives under test: `#pragma omp target map (to:s.v.b, s.u, s.x[0:z + 2]) map (tofrom:s.y[3:3]) map (from: s.w, s.z[z + 1:z + 3], err)`, `#pragma omp target data map (tofrom: s)`, `#pragma omp target map (always to: s.w, s.x[1], err) map (alloc:s.u, s.v.b, s.z[z:z + 1])`, `#pragma omp target data map (from: s.w, s.x[0:2]) map (to: s.v.b, s.u)`, `#pragma omp target map (always to: s.w, s.x[0:2], err) map (alloc:s.u, s.v.b)`.
