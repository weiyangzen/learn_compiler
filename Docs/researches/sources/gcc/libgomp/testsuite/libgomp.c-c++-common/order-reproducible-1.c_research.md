# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/order-reproducible-1.c

## Purpose
This file exercises schedule modifiers, reproducibility, and ordered execution guarantees in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is teams, loop, and the validation style is abort-on-mismatch validation. Operationally, the test prepares scalar or array state, distributes work across OpenMP execution agents, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `main`. Directive coverage centers on `teams` and `loop`. Support code relies on `abort` and `usleep`.

## Control Flow
Execution starts in `main` It prepares scalar or array state, then distributes work across OpenMP execution agents through teams, loop. The final phase uses abort-on-mismatch validation to terminate on the first semantic mismatch.

## Dependencies
Direct includes are `<unistd.h>` and `<stdlib.h>`.

## Integration Points
No `dg-*` metadata is embedded in the file, so it relies on default testsuite compilation rules. Integration points for the compiler/runtime path are the standard GCC/libgomp testsuite compile-and-run harness. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
Ordering tests are vulnerable to scheduler changes that preserve throughput but violate monotonic, nonmonotonic, reproducible, or ordered guarantees.

## Test/Build Signals
The primary signal is abort-on-mismatch validation. File-local evidence comes from abort-on-mismatch validation, while the surrounding harness interprets none to decide whether the case should run, only link, or only compile.
