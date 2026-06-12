# Research: sources/linux/tools/testing/selftests/futex/functional/futex_numa_mpol.c

## Purpose
Kselftest harness for futex2 NUMA memory boundary behavior and optional MPOL/home-node hints.

## Important APIs/Data Structures
Uses `struct futex32_numa`, `thread_args`, `MAX_THREADS`, futex2 flags, pthread barriers, `mmap/mprotect`, and optional libnuma APIs `mbind` and `numa_set_mempolicy_home_node`.

## Control Flow
Creates many waiter threads, wakes them with expected success or expected errno, validates thread results, tests aligned/misaligned/inaccessible/read-only mappings, then optionally validates MPOL-reported node values.

## Dependencies
Requires futex2 NUMA support, pthreads, mmap protection semantics, and optional libnuma 2.0.18+.

## Integration Points
Built and run by futex functional runner.

## Risks
Thread scheduling and memory-policy support can vary. MPOL coverage skips when libnuma is absent and may depend on available NUMA nodes.

## Test/Build Signals
Harness pass/fail/skip messages identify boundary tests and optional MPOL hint coverage.
