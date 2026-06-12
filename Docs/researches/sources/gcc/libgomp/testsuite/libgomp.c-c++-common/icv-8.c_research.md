# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/icv-8.c

## Purpose
This file exercises internal control variable getter/setter semantics across teams and parallel regions in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is none, and the validation style is return-code based validation. Operationally, the test prepares scalar or array state, executes a mostly host-side validation path, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `main`.

## Control Flow
Execution starts in `main` It prepares scalar or array state, then executes a mostly host-side validation path through none. The final phase uses return-code based validation to terminate on the first semantic mismatch.

## Dependencies
Direct includes are `<omp.h>` and `<stdlib.h>`. The OpenMP runtime dependency is explicit through `omp.h` and libgomp entry points.

## Integration Points
Testsuite metadata includes `dg-do run`, `dg-set-target-env-var OMP_NUM_TEAMS_DEV_1234567890 "42"`, `dg-set-target-env-var OMP_NUM_TEAMS_DEV_ "43"`, `dg-set-target-env-var OMP_NUM_TEAMS_DEV_01 "44"`, `dg-set-target-env-var OMP_NUM_TEAMS_DEV_a "45"`, `dg-set-target-env-var OMP_NUM_TEAMS_DEV_12345678901 "46"`, `dg-set-target-env-var OMP_NUM_TEAMS_DEV_-1 "47"`, `dg-set-target-env-var "OMP_NUM_TEAMS_DEV_ 1" "48"`, `dg-set-target-env-var "OMP_NUM_TEAMS_DEV_00" "49"`, `dg-output ".*Invalid device number in OMP_NUM_TEAMS_DEV_=43.*" { target native`, `dg-output ".*Invalid device number in OMP_NUM_TEAMS_DEV_01=44.*" { target native`, `dg-output ".*Invalid device number in OMP_NUM_TEAMS_DEV_a=45.*" { target native`, `dg-output ".*Invalid device number in OMP_NUM_TEAMS_DEV_12345678901=46.*" { target native`, `dg-output ".*Invalid device number in OMP_NUM_TEAMS_DEV_-1=47.*" { target native`, `dg-output ".*Invalid device number in OMP_NUM_TEAMS_DEV_ 1=48.*" { target native`, and `dg-output ".*Invalid device number in OMP_NUM_TEAMS_DEV_00=49.*" { target native`. Integration points for the compiler/runtime path are OpenMP runtime entry points declared in `omp.h`. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
ICV tests are sensitive to scope rules between encountering tasks, teams regions, and nested parallelism; a value can look right in one region and leak in another.

## Test/Build Signals
The primary signal is successful execution under the libgomp testsuite and return-code based validation. File-local evidence comes from return-code based validation, while the surrounding harness interprets dg-do run, dg-set-target-env-var OMP_NUM_TEAMS_DEV_1234567890 "42", dg-set-target-env-var OMP_NUM_TEAMS_DEV_ "43", dg-set-target-env-var OMP_NUM_TEAMS_DEV_01 "44", dg-set-target-env-var OMP_NUM_TEAMS_DEV_a "45", dg-set-target-env-var OMP_NUM_TEAMS_DEV_12345678901 "46", and 10 more to decide whether the case should run, only link, or only compile.
