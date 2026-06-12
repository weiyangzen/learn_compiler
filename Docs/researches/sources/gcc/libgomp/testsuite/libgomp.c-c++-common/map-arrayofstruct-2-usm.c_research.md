# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/map-arrayofstruct-2-usm.c

## Purpose
This file exercises mapping of pointer-containing structs and array-of-struct slices in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is none, and the validation style is return-code based validation. Operationally, the test prepares scalar or array state, executes a mostly host-side validation path, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
.

## Control Flow
The test body is expression-oriented and has no large helper stack It prepares scalar or array state, then executes a mostly host-side validation path through none. The final phase uses return-code based validation to terminate on the first semantic mismatch.

## Dependencies
Direct includes are `"map-arrayofstruct-2.c"`. Listed local includes are `map-arrayofstruct-2.c`.

## Integration Points
Testsuite metadata includes `dg-require-effective-target omp_usm`. Integration points for the compiler/runtime path are local helper includes `map-arrayofstruct-2.c`. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
These tests sit near specification edge cases; aliasing and partially overlapping mapped sections can regress either correctness or legacy-compatibility behavior.

## Test/Build Signals
The primary signal is return-code based validation and satisfaction of the effective-target gate encoded in the `dg` metadata. File-local evidence comes from return-code based validation, while the surrounding harness interprets dg-require-effective-target omp_usm to decide whether the case should run, only link, or only compile.
