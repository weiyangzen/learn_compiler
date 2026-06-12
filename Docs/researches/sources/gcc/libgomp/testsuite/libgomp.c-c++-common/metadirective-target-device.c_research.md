# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/metadirective-target-device.c

## Purpose
This file exercises metadirective resolution by target device, construct, or implementation traits in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is metadirective, target, nothing, and the validation style is printed diagnostics followed by explicit failure paths. Operationally, the test prepares scalar or array state, selects code paths through compiler or runtime variant resolution and enters at least one target/offload region, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `check_explicit_device`, `check_implicit_device`, and `main`. OpenMP runtime APIs used directly are `omp_set_default_device` and `omp_get_num_devices`. Directive coverage centers on `metadirective`, `target`, and `nothing`. Support code relies on `printf`.

## Control Flow
Execution starts in `main` It prepares scalar or array state, then selects code paths through compiler or runtime variant resolution and enters at least one target/offload region through metadirective, target, nothing. The final phase uses printed diagnostics followed by explicit failure paths to terminate on the first semantic mismatch.

## Dependencies
Direct includes are `<omp.h>`, `<stdlib.h>`, and `<stdio.h>`. The OpenMP runtime dependency is explicit through `omp.h` and libgomp entry points.

## Integration Points
No `dg-*` metadata is embedded in the file, so it relies on default testsuite compilation rules. Integration points for the compiler/runtime path are libgomp target runtime and offload plugin hooks and OpenMP runtime entry points declared in `omp.h`. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
Metadirective resolution is highly context-sensitive; backend trait support, host fallback, and nesting legality all affect which directive the compiler materializes. It also carries `PR112779` as explicit bug provenance.

## Test/Build Signals
The primary signal is printed diagnostics followed by explicit failure paths. File-local evidence comes from printed diagnostics followed by explicit failure paths, while the surrounding harness interprets none to decide whether the case should run, only link, or only compile.
