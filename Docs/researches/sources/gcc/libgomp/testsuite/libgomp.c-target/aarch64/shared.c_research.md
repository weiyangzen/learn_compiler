# Research: sources/gcc/libgomp/testsuite/libgomp.c-target/aarch64/shared.c

## Purpose
Validates that SVE vectors and associated pointers behave correctly under OpenMP shared-data semantics and explicit `shared(...)` clauses on AArch64.

## Important APIs/Data Structures
Key data types are Arm SVE vector types from `arm_sve.h` such as `svint32_t`, plus OpenMP-scoped vector locals and globals. Principal OpenMP constructs are parallel default (shared) num_threads (10); barrier; barrier; barrier; barrier; parallel shared (a, b, p) num_threads (12); ... . Notable dependencies visible at the source level are arm_sve.h, stdlib.h, omp.h.

## Control Flow
The file is driven by main. `main` or the top-level helper sets up test state, enters the OpenMP construct under test, and validates the final state with `abort`, `assert`, or expected diagnostics.

## Dependencies
Source-level includes: arm_sve.h, stdlib.h, omp.h. Harness directives request: options "-msve-vector-bits=256 -fopenmp -O2".

## Integration Points
These files connect GCC’s AArch64 OpenMP lowering with SVE code generation and libgomp runtime scoping semantics. They are particularly sensitive to ABI and lane-preservation issues around vector-typed variables.

## Risks
Primary risk is target sensitivity: failures may reflect SVE availability, vector-bit assumptions, or backend lowering bugs rather than generic libgomp scheduling issues.

## Test/Build Signals
Harness/build directives: options "-msve-vector-bits=256 -fopenmp -O2". Runtime validation is mostly inline through `abort`, `__builtin_abort`, or `assert`, so any semantic mismatch terminates the test immediately.
