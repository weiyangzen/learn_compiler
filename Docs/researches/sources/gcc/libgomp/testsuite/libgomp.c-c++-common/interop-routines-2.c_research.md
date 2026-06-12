# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/interop-routines-2.c

## Purpose
This file exercises interop object lifecycle and interop runtime entry points in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is declare target, target, and the validation style is explicit `assert` checks. Operationally, the test prepares scalar or array state, enters at least one target/offload region, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `target_test` and `main`. OpenMP runtime APIs used directly are `omp_is_initial_device`, `omp_get_interop_rc_desc`, `omp_irc_empty`, `omp_get_num_interop_properties`, `omp_get_interop_name`, `omp_get_interop_type_desc`, `omp_get_interop_int`, `omp_get_interop_ptr`, `omp_get_interop_str`, and `omp_get_num_devices`. Directive coverage centers on `declare target` and `target`. Preprocessor hooks that shape the generated test include `assert`. Support code relies on `abort`, `assert`, and `strcmp`.

## Control Flow
Execution starts in `main` It prepares scalar or array state, then enters at least one target/offload region through declare target, target. The final phase uses explicit `assert` checks to terminate on the first semantic mismatch.

## Dependencies
Direct includes are `<stddef.h>`, `<stdlib.h>`, `<string.h>`, and `<omp.h>`. The OpenMP runtime dependency is explicit through `omp.h` and libgomp entry points.

## Integration Points
Testsuite metadata includes `dg-do run { target { offload_device`. Integration points for the compiler/runtime path are libgomp target runtime and offload plugin hooks and OpenMP runtime entry points declared in `omp.h`. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
Interop handles are opaque, so the key risk is lifecycle mishandling or clause ordering that leaves stale handles or ignores dependency constraints.

## Test/Build Signals
The primary signal is successful execution under the libgomp testsuite and explicit `assert` checks. File-local evidence comes from explicit `assert` checks, while the surrounding harness interprets dg-do run { target { offload_device to decide whether the case should run, only link, or only compile.
