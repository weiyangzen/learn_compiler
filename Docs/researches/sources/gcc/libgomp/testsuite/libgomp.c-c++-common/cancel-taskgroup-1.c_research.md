# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/cancel-taskgroup-1.c

## Purpose
Tests taskgroup cancellation in a recursive tree search that spawns tasks for child subtrees. The goal is to ensure that once one branch finds the target, cancellation stops sibling exploration without losing the found result.

## Important APIs / Data Structures
The key data structure is binary-tree node `struct T` with two child pointers and a value. Important APIs and directives are `search`, `searchp`, `#pragma omp task`, `#pragma omp atomic write`, `#pragma omp cancel taskgroup`, `#pragma omp taskwait`, and the enclosing `parallel` / `single` / `taskgroup` sequence.

## Control Flow
`search` recursively spawns up to two child tasks when the depth is below 10, captures the first non-NULL recursive result into shared `ret`, and cancels the surrounding taskgroup when a match is found. `main` builds a complete binary tree in an array, then repeatedly searches for random values and asserts that the returned pointer is exactly the matching node.

## Dependencies
It depends on `<stdlib.h>` and `<omp.h>`, with `OMP_CANCELLATION` enabled by the harness. The recursive task semantics rely on correct behavior from `task.c`.

## Integration Points
This test is a direct consumer of taskgroup cancellation and `taskwait` behavior in `task.c`. It is a stronger functional integration case than the shorter cancellation tests because it combines recursion, shared result publication, and cancellation.

## Risks
The search relies on cancellation to prune work but still requires deterministic publication of the found node through an atomic write. Bugs in taskgroup cancellation, task scheduling, or shared-result visibility could lead to wrong pointers or excessive work.

## Test / Build Signals
The run test uses `OMP_CANCELLATION=true` and a realistic recursive workload rather than a minimal kernel. Repeating the search 50 times over a large tree provides a stronger behavioral signal than a single call.
