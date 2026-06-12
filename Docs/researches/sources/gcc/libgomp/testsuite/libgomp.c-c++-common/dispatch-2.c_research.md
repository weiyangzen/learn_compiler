# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/dispatch-2.c

## Purpose
This file exercises dispatch-time variant selection and device-pointer argument adjustment in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is declare variant, dispatch, target data, distribute parallel for, parallel for, target, and 1 more, and the validation style is printed diagnostics followed by explicit failure paths. Operationally, the test allocates working storage, selects code paths through compiler or runtime variant resolution, enters at least one target/offload region, and distributes work across OpenMP execution agents, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `foo`, `baz`, `bar`, `test`, and `main`. OpenMP runtime APIs used directly are `omp_get_num_devices`. Directive coverage centers on `declare variant`, `dispatch`, `target data`, `distribute parallel for`, `parallel for`, `target`, and `for`. Support code relies on `fprintf` and `malloc`.

## Control Flow
Execution starts in `main` It allocates working storage, then selects code paths through compiler or runtime variant resolution, enters at least one target/offload region, and distributes work across OpenMP execution agents through declare variant, dispatch, target data, distribute parallel for, parallel for, target, and 1 more. The final phase uses printed diagnostics followed by explicit failure paths to terminate on the first semantic mismatch.

## Dependencies
Direct includes are `<omp.h>`, `<stdio.h>`, and `<stdlib.h>`. The OpenMP runtime dependency is explicit through `omp.h` and libgomp entry points.

## Integration Points
No `dg-*` metadata is embedded in the file, so it relies on default testsuite compilation rules. Integration points for the compiler/runtime path are libgomp target runtime and offload plugin hooks and OpenMP runtime entry points declared in `omp.h`. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
Dispatch coverage is brittle around `adjust_args`, device-pointer conversion, and vendor trait matching, all of which depend on correct construct context.

## Test/Build Signals
The primary signal is printed diagnostics followed by explicit failure paths. File-local evidence comes from printed diagnostics followed by explicit failure paths, while the surrounding harness interprets none to decide whether the case should run, only link, or only compile.
