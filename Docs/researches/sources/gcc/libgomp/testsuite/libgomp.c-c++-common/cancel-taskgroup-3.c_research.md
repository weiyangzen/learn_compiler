# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/cancel-taskgroup-3.c

## Purpose
Tests taskgroup cancellation in the presence of task reductions and threadprivate state. It ensures cancellation does not corrupt reduction results or leak cancellation status into later tasks unexpectedly.

## Important APIs / Data Structures
The file uses global `int t` marked `#pragma omp threadprivate(t)`, task reductions via `reduction (task, +: a)` and `in_reduction (+: a)`, `cancel taskgroup`, `taskwait`, and `omp_get_cancellation`. No complex structs are involved.

## Control Flow
The first taskgroup cancels early, waits, then runs a `for` loop with task reductions and verifies that the reduction result remains 64 despite spawned tasks checking cancellation. The second taskgroup moves the cancellation into one of the `in_reduction` tasks, copies threadprivate `t` into local `p`, and then starts another task that asserts `omp_get_cancellation()` is not spuriously true when `p` indicates prior threadprivate state.

## Dependencies
It depends on `<stdlib.h>` and `<omp.h>`, and the `dg-do run { target tls_runtime }` directive requires a runtime with thread-local storage support. `OMP_CANCELLATION=true` must also be enabled by the harness.

## Integration Points
This test ties together several runtime features from `task.c`: taskgroup cancellation, task reductions, and task scheduling around `taskwait`. It is one of the more integrated cancellation tests in the subset.

## Risks
Combining cancellation with reductions and threadprivate variables creates several opportunities for subtle state leaks or premature task suppression. Because the reduction result is checked exactly, even small bookkeeping errors are likely to show up.

## Test / Build Signals
The `tls_runtime` requirement and the use of task reductions are the strongest signals. It is a run test that probes more than pure cancellation by adding reduction correctness constraints.
