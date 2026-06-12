# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/icv-4.c

## Purpose
This file exercises internal control variable getter/setter semantics across teams and parallel regions in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is teams, and the validation style is abort-on-mismatch validation. Operationally, the test consults environment-driven runtime state, distributes work across OpenMP execution agents, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `main` and `getenv`. OpenMP runtime APIs used directly are `omp_get_max_teams`, `omp_set_num_teams`, `omp_get_teams_thread_limit`, `omp_set_teams_thread_limit`, `omp_get_num_teams`, `omp_get_team_num`, and `omp_get_thread_limit`. Directive coverage centers on `teams`. Support code relies on `abort`, `getenv`, and `strcmp`.

## Control Flow
Execution starts in `main` It consults environment-driven runtime state, then distributes work across OpenMP execution agents through teams. The final phase uses abort-on-mismatch validation to terminate on the first semantic mismatch.

## Dependencies
Direct includes are `<omp.h>`, `<stdlib.h>`, and `<string.h>`. The OpenMP runtime dependency is explicit through `omp.h` and libgomp entry points.

## Integration Points
Testsuite metadata includes `dg-set-target-env-var OMP_NUM_TEAMS "6"` and `dg-set-target-env-var OMP_TEAMS_THREAD_LIMIT "12"`. Integration points for the compiler/runtime path are OpenMP runtime entry points declared in `omp.h`. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
ICV tests are sensitive to scope rules between encountering tasks, teams regions, and nested parallelism; a value can look right in one region and leak in another.

## Test/Build Signals
The primary signal is abort-on-mismatch validation. File-local evidence comes from abort-on-mismatch validation, while the surrounding harness interprets dg-set-target-env-var OMP_NUM_TEAMS "6", dg-set-target-env-var OMP_TEAMS_THREAD_LIMIT "12" to decide whether the case should run, only link, or only compile.
