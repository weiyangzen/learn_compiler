# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/declare_target-1.c

## Purpose
This file exercises host/device visibility of declared target globals or functions in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is declare target, target, for, and the validation style is abort-on-mismatch validation. Operationally, the test prepares scalar or array state, enters at least one target/offload region and distributes work across OpenMP execution agents, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `foo` and `main`. Directive coverage centers on `declare target`, `target`, and `for`. Support code relies on `__builtin_abort`.

## Control Flow
Execution starts in `main` It prepares scalar or array state, then enters at least one target/offload region and distributes work across OpenMP execution agents through declare target, target, for. The final phase uses abort-on-mismatch validation to terminate on the first semantic mismatch.

## Dependencies
.

## Integration Points
Testsuite metadata includes `dg-warning "use of 'omp declare target' as a synonym for 'omp begin declare target' has been deprecated since OpenMP 5.2 \\\[-Wdeprecated-openmp\\\]"`. Integration points for the compiler/runtime path are libgomp target runtime and offload plugin hooks. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
This path mainly catches mismatches between host declarations and device symbol emission, including unresolved references during offload linking. It also carries `PR c` as explicit bug provenance.

## Test/Build Signals
The primary signal is abort-on-mismatch validation. File-local evidence comes from abort-on-mismatch validation, while the surrounding harness interprets dg-warning "use of 'omp declare target' as a synonym for 'omp begin declare target' has been deprecated since OpenMP 5.2 \\\[-Wdeprecated-openmp\\\]" to decide whether the case should run, only link, or only compile.
