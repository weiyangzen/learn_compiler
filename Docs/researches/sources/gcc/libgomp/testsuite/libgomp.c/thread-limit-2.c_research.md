# Research: sources/gcc/libgomp/testsuite/libgomp.c/thread-limit-2.c

## Purpose
This file verifies OpenMP team hierarchy and nested parallel state reporting. The test is aimed at runtime accounting rather than computation: it creates nested regions and ensures the runtime never exceeds the configured global limit.

## Important APIs/Data Structures
Primary entry points or helpers are `main`. Notable directives/constructs include `omp parallel num_threads (8)`, `omp parallel num_threads (16)`, `omp target if (0)`, `omp teams thread_limit (6)`, `omp parallel num_threads (3)`, `omp parallel num_threads (6)`, `omp parallel num_threads (5)`, `omp parallel num_threads (2)`, and 2 more. Important runtime/library calls include `omp_get_thread_limit`, `omp_set_dynamic`, `omp_get_num_threads`, `abort`, `omp_set_nested`.

## Control Flow
`main` contains the full test scenario. The usual pattern is: initialize host data, enter one or more OpenMP/OpenACC constructs, then validate observed values or runtime state and terminate via `abort()`/`assert()` on any mismatch. Short sleeps are used to widen ordering windows so that dependency bugs become reproducible.

## Dependencies
Direct source dependencies are `<stdlib.h>`, `<unistd.h>`, `<omp.h>`, `"usleep.h"`. Semantically it depends on frontend lowering of OpenMP directives into libgomp runtime calls and, for offload tests, on whichever host or device plugin is active for the target.

## Integration Points
The source integrates with libgomp's OpenMP runtime and, for offload cases, the target plugin responsible for data mapping, launch, and host fallback behavior.

## Risks
These tests are intentionally narrow, so they can miss broader semantic regressions that only appear under different schedules, larger data sets, or alternate device plugins. Timing-based ordering checks can become flaky if the execution environment is heavily loaded or the scheduler changes task latency characteristics.

## Test/Build Signals
DejaGNU treats this as a runtime test; success means the process exits cleanly without hitting `abort`, `assert`, or `error stop`. Target environment setup is part of the contract, notably `OMP_THREAD_LIMIT=9`. Special build options used by the harness include `-Wno-deprecated-declarations`, `-Wno-deprecated-openmp`.
