# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/map-arrayofstruct-3.c

## Purpose
This file exercises mapping of pointer-containing structs and array-of-struct slices in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is target, and the validation style is explicit `assert` checks. Operationally, the test allocates working storage, enters at least one target/offload region, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `main`. Named data structures include `struct st`, `struct tt`, and `struct ut`. Directive coverage centers on `target`. Support code relies on `assert`, `calloc`, `free`, and `malloc`.

## Control Flow
Execution starts in `main` It allocates working storage, then enters at least one target/offload region through target. The final phase uses explicit `assert` checks to terminate on the first semantic mismatch.

## Dependencies
Direct includes are `<stdlib.h>` and `<assert.h>`. Within the listed subset it is consumed by `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/map-arrayofstruct-3-usm.c`.

## Integration Points
Testsuite metadata includes `dg-output "(\n|\r|\r\n)" { target offload_device_nonshared_as`, `dg-output "libgomp: Mapped array elements must be the same or in increasing address order .*(\n|\r|\r\n)+" { target offload_device_nonshared_as`, and `dg-shouldfail "" { offload_device_nonshared_as`. Integration points for the compiler/runtime path are reuse by listed companions `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/map-arrayofstruct-3-usm.c` and libgomp target runtime and offload plugin hooks. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
These tests sit near specification edge cases; aliasing and partially overlapping mapped sections can regress either correctness or legacy-compatibility behavior.

## Test/Build Signals
The primary signal is explicit `assert` checks. File-local evidence comes from explicit `assert` checks, while the surrounding harness interprets dg-output "(\n|\r|\r\n)" { target offload_device_nonshared_as, dg-output "libgomp: Mapped array elements must be the same or in increasing address order .*(\n|\r|\r\n)+" { target offload_device_nonshared_as, dg-shouldfail "" { offload_device_nonshared_as to decide whether the case should run, only link, or only compile.
