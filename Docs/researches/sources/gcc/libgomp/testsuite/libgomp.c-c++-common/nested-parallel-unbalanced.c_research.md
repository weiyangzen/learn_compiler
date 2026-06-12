# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/nested-parallel-unbalanced.c

## Purpose
This file exercises nested parallel region behavior with intentionally uneven work in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is parallel for, target, for, and the validation style is abort-on-mismatch validation. Operationally, the test prepares scalar or array state, enters at least one target/offload region and distributes work across OpenMP execution agents, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `main`. Directive coverage centers on `parallel for`, `target`, and `for`. Support code relies on `abort`.

## Control Flow
Execution starts in `main` It prepares scalar or array state, then enters at least one target/offload region and distributes work across OpenMP execution agents through parallel for, target, for. The final phase uses abort-on-mismatch validation to terminate on the first semantic mismatch.

## Dependencies
Direct includes are `<stdlib.h>`.

## Integration Points
No `dg-*` metadata is embedded in the file, so it relies on default testsuite compilation rules. Integration points for the compiler/runtime path are libgomp target runtime and offload plugin hooks. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
Nested-parallel coverage can become flaky if inner teams inherit the wrong limits or if unbalanced work reveals latent barrier bugs.

## Test/Build Signals
The primary signal is abort-on-mismatch validation. File-local evidence comes from abort-on-mismatch validation, while the surrounding harness interprets none to decide whether the case should run, only link, or only compile.
