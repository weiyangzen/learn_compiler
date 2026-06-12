# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/vector-length-128-4.c

## Purpose
Tests combined `num_workers(2)` and `vector_length(128)` clauses on a nested worker/vector loop structure.

## Important APIs/Data Structures
Uses the standard global arrays and a parallel region annotated with `num_workers(2)` and `vector_length(128)`. The nested loops explicitly separate `#pragma acc loop worker` from `#pragma acc loop vector`.

## Control Flow
`main` initializes data, launches a kernel where the outer loop partitions work into four worker chunks and the inner loop performs vectorized elementwise sums, then validates the full output array.

## Dependencies
Requires an NVIDIA OpenACC target, offload loop dumps, and `GOMP_DEBUG`. It depends on correct emission of both worker and vector dimensions from explicit source clauses.

## Integration Points
Checks that worker-level partitioning and vector-level partitioning cooperate correctly in the compiler metadata and the runtime launch configuration.

## Risks
Because the kernel shape is regular, subtle worker scheduling bugs might still produce correct results but wrong geometry. The tree-dump and debug checks are therefore essential to the test's value.

## Test/Build Signals
Success is host-side correctness plus a dump match for `oacc function (1, 2, 128)` and debug output showing `workers=2, vectors=128`.
