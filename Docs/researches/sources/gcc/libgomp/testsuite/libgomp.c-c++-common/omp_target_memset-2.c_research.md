# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/omp_target_memset-2.c

## Purpose
This file exercises task dependence edges, depobj state, and dependence-clause variants in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is depobj, taskwait, parallel for, target, for, and the validation style is abort-on-mismatch validation. Operationally, the test prepares scalar or array state, enters at least one target/offload region, distributes work across OpenMP execution agents, and builds ordered task or dependence relationships, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `main`. OpenMP runtime APIs used directly are `omp_get_num_devices`, `omp_target_alloc`, `omp_target_memset_async`, and `omp_target_free`. Directive coverage centers on `depobj`, `taskwait`, `parallel for`, `target`, and `for`. Support code relies on `__builtin_abort`.

## Control Flow
Execution starts in `main` It prepares scalar or array state, then enters at least one target/offload region, distributes work across OpenMP execution agents, and builds ordered task or dependence relationships through depobj, taskwait, parallel for, target, for. The final phase uses abort-on-mismatch validation to terminate on the first semantic mismatch.

## Dependencies
Direct includes are `<omp.h>`. The OpenMP runtime dependency is explicit through `omp.h` and libgomp entry points.

## Integration Points
No `dg-*` metadata is embedded in the file, so it relies on default testsuite compilation rules. Integration points for the compiler/runtime path are libgomp target runtime and offload plugin hooks and OpenMP runtime entry points declared in `omp.h`. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
Dependence tests are vulnerable to both under-synchronization and accidental over-serialization; either can hide until task timing or clause normalization changes. It also carries `PR libgomp/120444` as explicit bug provenance.

## Test/Build Signals
The primary signal is abort-on-mismatch validation. File-local evidence comes from abort-on-mismatch validation, while the surrounding harness interprets none to decide whether the case should run, only link, or only compile.
