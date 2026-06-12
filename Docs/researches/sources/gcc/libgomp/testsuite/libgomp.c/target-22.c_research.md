# Research: sources/gcc/libgomp/testsuite/libgomp.c/target-22.c

## Purpose
Self-checking libgomp testsuite case for offload mapping and device-visible state transitions. It keeps the scenario minimal so regressions show up as wrong values, unexpected return codes, or abort paths.

## Important APIs/Data Structures
- Primary directives: `#pragma omp target map (to:s.v.b[0:z + 7], s.u[z + 1:z + 4]) map (tofrom:s.s[3:3]) map (from: s.w[z:4], err) private (i)`.
- State carriers in the test body: structs `T`, `S`; arrays/buffers `a`, `b`, `c`, `u`, `s`, `w`; top-level state `struct T { int a; int *b; int c; };`; `struct S { int *s; char *u; struct T v; short *w; };`; `volatile int z;`.

## Control Flow
- Top-level function definitions in source order: `main`.
- `main` acts as the driver: it initializes state, enters the OpenMP construct under test directly or through helpers, then validates observable results before returning.
- OpenMP execution path: `#pragma omp target map (to:s.v.b[0:z + 7], s.u[z + 1:z + 4]) map (tofrom:s.s[3:3]) map (from: s.w[z:4], err) private (i)`.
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
- Key OpenMP directives under test: `#pragma omp target map (to:s.v.b[0:z + 7], s.u[z + 1:z + 4]) map (tofrom:s.s[3:3]) map (from: s.w[z:4], err) private (i)`.
