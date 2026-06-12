# Research: sources/gcc/libgomp/testsuite/libgomp.c/target-35.c

## Purpose
This libgomp OpenMP target test exercises OpenMP team hierarchy and nested parallel state reporting. It is a narrow regression test: the file drives one or more offload constructs, then checks the resulting host/device state with explicit comparisons or `abort()`.

## Important APIs/Data Structures
Primary entry points or helpers are `__attribute__`, `main`. Notable directives/constructs include `omp declare target`, `omp parallel for shared (a, b)`, `omp distribute dist_schedule (static, 1)`, `omp atomic`, `omp end declare target`, `omp target map(tofrom:err)`, `omp teams reduction(+:err)`, `omp distribute`, and 1 more. Important runtime/library calls include `omp_get_num_teams`, `omp_get_team_num`, `abort`.

## Control Flow
Helper routines `__attribute__` factor out reusable checks or kernels before `main` orchestrates the scenario. The usual pattern is: initialize host data, enter one or more OpenMP/OpenACC constructs, then validate observed values or runtime state and terminate via `abort()`/`assert()` on any mismatch.

## Dependencies
Direct source dependencies are `<omp.h>`, `<stdlib.h>`. Semantically it depends on frontend lowering of OpenMP directives into libgomp runtime calls and, for offload tests, on whichever host or device plugin is active for the target.

## Integration Points
The source integrates with libgomp's OpenMP runtime and, for offload cases, the target plugin responsible for data mapping, launch, and host fallback behavior.

## Risks
These tests are intentionally narrow, so they can miss broader semantic regressions that only appear under different schedules, larger data sets, or alternate device plugins.

## Test/Build Signals
The practical success signal is still conventional testsuite behavior: compile the file in its harness configuration and observe that all explicit runtime checks pass. Special build options used by the harness include `-Wno-deprecated-openmp`.
