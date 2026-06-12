# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/omp-default-device.c

## Purpose
This file exercises default device selection APIs and target-device propagation in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is target, and the validation style is abort-on-mismatch validation. Operationally, the test prepares scalar or array state, enters at least one target/offload region, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `is_same_dev` and `main`. OpenMP runtime APIs used directly are `omp_get_num_devices`, `omp_get_default_device`, `omp_get_device_num`, `omp_get_uid_from_device`, and `omp_set_default_device`. Directive coverage centers on `target`. Support code relies on `__builtin_abort`.

## Control Flow
Execution starts in `main` It prepares scalar or array state, then enters at least one target/offload region through target. The final phase uses abort-on-mismatch validation to terminate on the first semantic mismatch.

## Dependencies
Direct includes are `<omp.h>`. The OpenMP runtime dependency is explicit through `omp.h` and libgomp entry points.

## Integration Points
No `dg-*` metadata is embedded in the file, so it relies on default testsuite compilation rules. Integration points for the compiler/runtime path are libgomp target runtime and offload plugin hooks and OpenMP runtime entry points declared in `omp.h`. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
Default-device regressions usually come from inconsistent propagation between API state and subsequent target constructs.

## Test/Build Signals
The primary signal is abort-on-mismatch validation. File-local evidence comes from abort-on-mismatch validation, while the surrounding harness interprets none to decide whether the case should run, only link, or only compile.
