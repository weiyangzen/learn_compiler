# Research: sources/gcc/libgomp/testsuite/libgomp.c-target/aarch64/simd-aligned.c

## Purpose
Verifies code generation and runtime correctness for `#pragma omp simd` with explicit `aligned(...)` clauses on SVE-capable AArch64 targets.

## Important APIs/Data Structures
Key data types are Arm SVE vector types from `arm_sve.h` such as `svint32_t`, plus OpenMP-scoped vector locals and globals. Principal OpenMP constructs are simd aligned(p, q : 64) aligned (onesp : 128) private (va, vc) nontemporal (va, vc). Notable dependencies visible at the source level are arm_sve.h, stdint.h.

## Control Flow
The file is driven by main. `main` or the top-level helper sets up test state, enters the OpenMP construct under test, and validates the final state with `abort`, `assert`, or expected diagnostics.

## Dependencies
Source-level includes: arm_sve.h, stdint.h. Harness directives request: options "-msve-vector-bits=256 -fopenmp -O2".

## Integration Points
These files connect GCC’s AArch64 OpenMP lowering with SVE code generation and libgomp runtime scoping semantics. They are particularly sensitive to ABI and lane-preservation issues around vector-typed variables.

## Risks
Primary risk is target sensitivity: failures may reflect SVE availability, vector-bit assumptions, or backend lowering bugs rather than generic libgomp scheduling issues.

## Test/Build Signals
Harness/build directives: options "-msve-vector-bits=256 -fopenmp -O2". Runtime validation is mostly inline through `abort`, `__builtin_abort`, or `assert`, so any semantic mismatch terminates the test immediately.
