# Research: sources/linux/tools/testing/selftests/futex/functional/futex_numa.c

## Purpose
Stress test for futex2 NUMA-aware locking and hash-bucket contention behavior.

## Important APIs/Data Structures
Defines `struct futex_numa_32` packing futex value and NUMA node into a 64-bit word, flags `N_LOCK`/`N_WAITERS`, thread args, and custom lock/unlock helpers using futex2 wait/wake.

## Control Flow
Parses thread/contender/sleep/nanosecond/NUMA options, starts optional contenders that intentionally abort futex waits, starts lock users that validate paired counters under the custom lock, sleeps, stops threads, joins, and reports totals/nodes.

## Dependencies
Requires pthreads, futex2 wait/wake syscalls, and optional `FUTEX2_NUMA` support.

## Integration Points
Built by the functional Makefile but not invoked by the provided `functional/run.sh`.

## Risks
Uses assertions and timing sleeps; failures may abort rather than emit kselftest-formatted results. Kernel futex2 support is required.

## Test/Build Signals
Prints observed NUMA node transitions and operation totals; assertion failures or syscall errors indicate regressions.
