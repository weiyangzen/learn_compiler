# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/nonmonotonic-2.c

## Purpose
This file exercises schedule modifiers, reproducibility, and ordered execution guarantees in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is none, and the validation style is return-code based validation. Operationally, the test prepares scalar or array state, executes a mostly host-side validation path, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Preprocessor hooks that shape the generated test include `NONMONOTONIC_TYPE` and `NONMONOTONIC_END`.

## Control Flow
The test body is expression-oriented and has no large helper stack It prepares scalar or array state, then executes a mostly host-side validation path through none. The final phase uses return-code based validation to terminate on the first semantic mismatch.

## Dependencies
Direct includes are `<omp.h>`, `<stdlib.h>`, and `"nonmonotonic-1.c"`. Listed local includes are `nonmonotonic-1.c`. The OpenMP runtime dependency is explicit through `omp.h` and libgomp entry points.

## Integration Points
Testsuite metadata includes `dg-do run`. Integration points for the compiler/runtime path are local helper includes `nonmonotonic-1.c` and OpenMP runtime entry points declared in `omp.h`. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
Ordering tests are vulnerable to scheduler changes that preserve throughput but violate monotonic, nonmonotonic, reproducible, or ordered guarantees.

## Test/Build Signals
The primary signal is successful execution under the libgomp testsuite and return-code based validation. File-local evidence comes from return-code based validation, while the surrounding harness interprets dg-do run to decide whether the case should run, only link, or only compile.
