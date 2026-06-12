# Research: sources/gcc/libgomp/testsuite/libgomp.c/target-critical-1.c

## Purpose
This libgomp OpenMP target test exercises critical-section semantics inside offloaded OpenMP code. It is a narrow regression test: the file drives one or more offload constructs, then checks the resulting host/device state with explicit comparisons or `abort()`.

## Important APIs/Data Structures
Primary entry points or helpers are `foo`, `main`. Notable directives/constructs include `omp declare target`, `omp parallel shared (A, nthreads)`, `omp master`, `omp for`, `omp critical (crit1)`, `omp end declare target`, `omp target map (from: res1, res2)`, `omp parallel shared (B, nthreads)`, and 1 more. Important runtime/library calls include `omp_get_num_threads`, `abort`. Key data structures or declarations visible in the file are `A`, `B`.

## Control Flow
Helper routines `foo` factor out reusable checks or kernels before `main` orchestrates the scenario. The usual pattern is: initialize host data, enter one or more OpenMP/OpenACC constructs, then validate observed values or runtime state and terminate via `abort()`/`assert()` on any mismatch.

## Dependencies
Direct source dependencies are `<omp.h>`, `<stdlib.h>`. Semantically it depends on frontend lowering of OpenMP directives into libgomp runtime calls and, for offload tests, on whichever host or device plugin is active for the target.

## Integration Points
The source integrates with libgomp's OpenMP runtime and, for offload cases, the target plugin responsible for data mapping, launch, and host fallback behavior.

## Risks
These tests are intentionally narrow, so they can miss broader semantic regressions that only appear under different schedules, larger data sets, or alternate device plugins.

## Test/Build Signals
DejaGNU treats this as a runtime test; success means the process exits cleanly without hitting `abort`, `assert`, or `error stop`. Special build options used by the harness include `-Wno-deprecated-openmp`.
