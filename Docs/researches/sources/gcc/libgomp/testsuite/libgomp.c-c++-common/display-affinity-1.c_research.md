# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/display-affinity-1.c

## Purpose
This file exercises display-affinity formatting and affinity-related runtime state in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is none, and the validation style is abort-on-mismatch validation. Operationally, the test initializes buffers and consults environment-driven runtime state, distributes work across OpenMP execution agents, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `main`. OpenMP runtime APIs used directly are `omp_get_affinity_format`, `omp_set_affinity_format`, `omp_display_affinity`, and `omp_capture_affinity`. Preprocessor hooks that shape the generated test include `FMT`. Support code relies on `abort`, `getenv`, `memcmp`, `memset`, `strcmp`, and `strncmp`.

## Control Flow
Execution starts in `main` It initializes buffers and consults environment-driven runtime state, then distributes work across OpenMP execution agents through none. The final phase uses abort-on-mismatch validation to terminate on the first semantic mismatch.

## Dependencies
Direct includes are `<omp.h>`, `<string.h>`, and `<stdlib.h>`. The OpenMP runtime dependency is explicit through `omp.h` and libgomp entry points.

## Integration Points
Testsuite metadata includes `dg-set-target-env-var OMP_PROC_BIND "spread,close"`, `dg-set-target-env-var OMP_PLACES "cores"`, `dg-set-target-env-var OMP_NUM_THREADS "4"`, and `dg-set-target-env-var OMP_AFFINITY_FORMAT "hello"`. Integration points for the compiler/runtime path are OpenMP runtime entry points declared in `omp.h`. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
Affinity output tests can be noisy if formatting, environment parsing, or hardware-topology handling changes across targets.

## Test/Build Signals
The primary signal is abort-on-mismatch validation. File-local evidence comes from abort-on-mismatch validation, while the surrounding harness interprets dg-set-target-env-var OMP_PROC_BIND "spread,close", dg-set-target-env-var OMP_PLACES "cores", dg-set-target-env-var OMP_NUM_THREADS "4", dg-set-target-env-var OMP_AFFINITY_FORMAT "hello" to decide whether the case should run, only link, or only compile.
