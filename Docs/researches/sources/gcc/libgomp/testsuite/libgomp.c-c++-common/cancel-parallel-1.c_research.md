# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/cancel-parallel-1.c

## Purpose
Verifies that `cancel parallel` does not spuriously make `omp_get_cancellation()` report active cancellation to ordinary code paths inside the affected region. It checks both a plain `for` region and a `taskgroup` nested inside `parallel`.

## Important APIs / Data Structures
The file uses `omp_get_thread_num`, `omp_get_cancellation`, `#pragma omp cancel parallel`, `#pragma omp for`, and `#pragma omp taskgroup` with nested tasks. Its only data is a local array `a[64]`.

## Control Flow
`main` enters one parallel region where thread 0 issues `cancel parallel` after a barrier, then all threads execute a `for` loop and assert that `omp_get_cancellation()` is false. It repeats the pattern in a second parallel region that wraps the loop-generated tasks inside a `taskgroup`.

## Dependencies
It depends on `<stdlib.h>` and `<omp.h>`, and on the harness enabling `OMP_CANCELLATION=true` via the DejaGNU directive. Correct parallel and task runtime behavior is required.

## Integration Points
This test connects directly to cancellation handling in `task.c`, especially around barrier-cancel state and taskgroup interaction. It complements the more taskgroup-focused cancellation tests in `cancel-taskgroup-1.c` through `cancel-taskgroup-4.c`.

## Risks
Cancellation semantics are subtle, and the test is guarding against over-propagation of cancellation state to queries that should remain false here. Timing differences between threads could hide some races, but the barrier narrows that window.

## Test / Build Signals
The `dg-set-target-env-var OMP_CANCELLATION "true"` directive is essential. The file is a run test that uses `omp_get_cancellation()` as the observable signal rather than checking produced loop results.
