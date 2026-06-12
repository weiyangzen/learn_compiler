# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/lastprivate-conditional-6.c

## Purpose
This file exercises conditional lastprivate propagation across different loop schedules in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is task, and the validation style is abort-on-mismatch validation. Operationally, the test prepares scalar or array state, distributes work across OpenMP execution agents and builds ordered task or dependence relationships, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `foo`, `bar`, `baz`, and `main`. Directive coverage centers on `task`. Support code relies on `abort`.

## Control Flow
Execution starts in `main` It prepares scalar or array state, then distributes work across OpenMP execution agents and builds ordered task or dependence relationships through task. The final phase uses abort-on-mismatch validation to terminate on the first semantic mismatch.

## Dependencies
Direct includes are `<stdlib.h>`.

## Integration Points
No `dg-*` metadata is embedded in the file, so it relies on default testsuite compilation rules. Integration points for the compiler/runtime path are the standard GCC/libgomp testsuite compile-and-run harness. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
Conditional lastprivate is a corner case for privatization and final-value selection, especially with different schedules and collapsed loops.

## Test/Build Signals
The primary signal is abort-on-mismatch validation. File-local evidence comes from abort-on-mismatch validation, while the surrounding harness interprets none to decide whether the case should run, only link, or only compile.
