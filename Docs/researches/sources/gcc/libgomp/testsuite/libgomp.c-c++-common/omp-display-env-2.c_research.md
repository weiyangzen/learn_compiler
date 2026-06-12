# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/omp-display-env-2.c

## Purpose
This file exercises runtime environment display and formatting output in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is none, and the validation style is abort-on-mismatch validation. Operationally, the test prepares scalar or array state, executes a mostly host-side validation path, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `main`. OpenMP runtime APIs used directly are `omp_display_env`, `omp_set_num_teams`, and `omp_get_max_teams`. Support code relies on `abort`.

## Control Flow
Execution starts in `main` It prepares scalar or array state, then executes a mostly host-side validation path through none. The final phase uses abort-on-mismatch validation to terminate on the first semantic mismatch.

## Dependencies
Direct includes are `<omp.h>` and `<stdlib.h>`. The OpenMP runtime dependency is explicit through `omp.h` and libgomp entry points.

## Integration Points
Testsuite metadata includes `dg-do run`, `dg-set-target-env-var OMP_NUM_TEAMS "42"`, and `dg-output ".*\\\[host] OMP_NUM_TEAMS = '42'.*\\\[host] OMP_NUM_TEAMS = '42'" { target native`. Integration points for the compiler/runtime path are OpenMP runtime entry points declared in `omp.h`. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
Display-env output is sensitive to environment parsing and formatting changes, which may be target- or locale-dependent.

## Test/Build Signals
The primary signal is successful execution under the libgomp testsuite and abort-on-mismatch validation. File-local evidence comes from abort-on-mismatch validation, while the surrounding harness interprets dg-do run, dg-set-target-env-var OMP_NUM_TEAMS "42", dg-output ".*\\\[host] OMP_NUM_TEAMS = '42'.*\\\[host] OMP_NUM_TEAMS = '42'" { target native to decide whether the case should run, only link, or only compile.
