# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/cancel-taskgroup-2.c

## Purpose
Checks taskgroup cancellation in two short scenarios: immediate cancellation from a single task and cancellation reached through explicit `cancellation point taskgroup` constructs. It is a minimal semantics regression for taskgroup cancellation points.

## Important APIs / Data Structures
The file uses `#pragma omp taskgroup`, `#pragma omp task`, `#pragma omp cancel taskgroup`, `#pragma omp cancellation point taskgroup`, `omp_get_cancellation`, and `usleep` for timing separation. There are no custom data structures.

## Control Flow
The first parallel/taskgroup/task sequence immediately cancels the taskgroup and then asserts that `omp_get_cancellation()` does not unexpectedly report true. The second scenario creates 50 tasks inside a taskgroup, has each task reach a cancellation point, sleep briefly, and conditionally cancel the group once `i > 5`.

## Dependencies
It depends on `<stdlib.h>`, `<unistd.h>`, and `<omp.h>`, with the harness enabling `OMP_CANCELLATION=true`. Correct task scheduling and cancellation-point handling in the runtime are required.

## Integration Points
This case directly exercises the cancellation-point logic implemented in `task.c` and complements the deeper tree-search and taskloop-based cancellation tests. It is especially useful as a concise reproducer when broader cases fail.

## Risks
The small sleeps make the behavior somewhat timing-shaped, though the semantic checks are still coarse. Incorrect propagation of cancellation state or mishandling of cancellation points would surface here quickly.

## Test / Build Signals
The environment directive enabling cancellation and the explicit `cancellation point taskgroup` pragma are the key signals. It is a straightforward run test with timing hints only to increase overlap.
