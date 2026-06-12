# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/interop-2.c

## Purpose
This file exercises interop object lifecycle and interop runtime entry points in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is interop, target, and the validation style is abort-on-mismatch validation. Operationally, the test prepares scalar or array state, enters at least one target/offload region, builds ordered task or dependence relationships, and creates and tears down opaque interop handles, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `states` and `main`. OpenMP runtime APIs used directly are `omp_get_num_devices`. Directive coverage centers on `interop` and `target`. Support code relies on `__builtin_abort`.

## Control Flow
Execution starts in `main` It prepares scalar or array state, then enters at least one target/offload region, builds ordered task or dependence relationships, and creates and tears down opaque interop handles through interop, target. The final phase uses abort-on-mismatch validation to terminate on the first semantic mismatch.

## Dependencies
Direct includes are `<omp.h>`. The OpenMP runtime dependency is explicit through `omp.h` and libgomp entry points.

## Integration Points
Testsuite metadata includes `dg-do run` and `dg-additional-options "-lm"`. Integration points for the compiler/runtime path are libgomp target runtime and offload plugin hooks and OpenMP runtime entry points declared in `omp.h`. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
Interop handles are opaque, so the key risk is lifecycle mishandling or clause ordering that leaves stale handles or ignores dependency constraints.

## Test/Build Signals
The primary signal is successful execution under the libgomp testsuite, abort-on-mismatch validation, and the extra front-end options embedded in the test metadata. File-local evidence comes from abort-on-mismatch validation, while the surrounding harness interprets dg-do run, dg-additional-options "-lm" to decide whether the case should run, only link, or only compile.
