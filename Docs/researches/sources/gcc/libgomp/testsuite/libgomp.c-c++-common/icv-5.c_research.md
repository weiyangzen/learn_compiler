# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/icv-5.c

## Purpose
This file exercises internal control variable getter/setter semantics across teams and parallel regions in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is teams, target, and the validation style is abort-on-mismatch validation. Operationally, the test prepares scalar or array state, enters at least one target/offload region and distributes work across OpenMP execution agents, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `main`. OpenMP runtime APIs used directly are `omp_get_max_teams`, `omp_get_teams_thread_limit`, `omp_get_num_teams`, `omp_get_team_num`, `omp_get_thread_limit`, `omp_get_thread_num`, `omp_set_num_teams`, `omp_set_teams_thread_limit`, and `omp_get_num_devices`. Directive coverage centers on `teams` and `target`. Support code relies on `abort`.

## Control Flow
Execution starts in `main` It prepares scalar or array state, then enters at least one target/offload region and distributes work across OpenMP execution agents through teams, target. The final phase uses abort-on-mismatch validation to terminate on the first semantic mismatch.

## Dependencies
Direct includes are `<omp.h>`, `<stdlib.h>`, and `<unistd.h>`. The OpenMP runtime dependency is explicit through `omp.h` and libgomp entry points.

## Integration Points
Testsuite metadata includes `dg-do run`, `dg-set-target-env-var OMP_NUM_TEAMS_ALL "3"`, `dg-set-target-env-var OMP_NUM_TEAMS_DEV "4"`, `dg-set-target-env-var OMP_NUM_TEAMS "5"`, `dg-set-target-env-var OMP_NUM_TEAMS_DEV_0 "6"`, `dg-set-target-env-var OMP_NUM_TEAMS_DEV_1 "7"`, `dg-set-target-env-var OMP_NUM_TEAMS_DEV_2 "8"`, `dg-set-target-env-var OMP_TEAMS_THREAD_LIMIT_ALL "2"`, `dg-set-target-env-var OMP_TEAMS_THREAD_LIMIT_DEV "3"`, `dg-set-target-env-var OMP_TEAMS_THREAD_LIMIT "4"`, `dg-set-target-env-var OMP_TEAMS_THREAD_LIMIT_DEV_0 "5"`, `dg-set-target-env-var OMP_TEAMS_THREAD_LIMIT_DEV_1 "6"`, and `dg-set-target-env-var OMP_TEAMS_THREAD_LIMIT_DEV_2 "7"`. Integration points for the compiler/runtime path are libgomp target runtime and offload plugin hooks and OpenMP runtime entry points declared in `omp.h`. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
ICV tests are sensitive to scope rules between encountering tasks, teams regions, and nested parallelism; a value can look right in one region and leak in another.

## Test/Build Signals
The primary signal is successful execution under the libgomp testsuite and abort-on-mismatch validation. File-local evidence comes from abort-on-mismatch validation, while the surrounding harness interprets dg-do run, dg-set-target-env-var OMP_NUM_TEAMS_ALL "3", dg-set-target-env-var OMP_NUM_TEAMS_DEV "4", dg-set-target-env-var OMP_NUM_TEAMS "5", dg-set-target-env-var OMP_NUM_TEAMS_DEV_0 "6", dg-set-target-env-var OMP_NUM_TEAMS_DEV_1 "7", and 7 more to decide whether the case should run, only link, or only compile.
