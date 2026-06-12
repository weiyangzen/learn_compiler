# Research: sources/linux/tools/testing/selftests/sync/sync_stress_parallelism.c

## Purpose
`sync_stress_parallelism.c` stress-tests two threads sharing one sw_sync timeline as a turn-taking synchronization primitive. It validates that timeline increments serialize access to a shared counter without additional locking.

## Important APIs/Data Structures
The file defines a static `test_data_two_threads` struct with `iterations`, `timeline`, and `counter`, a worker routine `test_stress_two_threads_shared_timeline_thread()`, and the exported test `test_stress_two_threads_shared_timeline()`.

## Control Flow
The test creates a timeline, initializes `iterations` to `1 << 16`, starts two pthreads with thread ids 0 and 1, and waits for both to finish. Each thread creates a fence at `i * 2 + thread_id`, waits indefinitely for that point, asserts the shared counter equals the expected turn value, increments the counter, advances the timeline by one, and destroys the fence. The final assertion checks the counter reached twice the iteration count.

## Dependencies
It depends on pthreads, sw_sync timeline/fence operations, `sync_wait()`, and kselftest assertions.

## Integration Points
`sync_test.c` runs this as the first stress test. It specifically stresses wait/wake ordering on one timeline rather than merge behavior.

## Risks
The shared counter is intentionally unsynchronized except by sw_sync ordering; if the kernel or userspace memory ordering assumptions are wrong, this test can expose races. Thread routine failures return values that are not inspected after `pthread_join()`, so some per-thread assertion failures may not be reflected unless they terminate the child process path as intended by the casted pthread entry.

## Test/Build Signals
A pass requires 131,072 ordered handoffs. Build requires pthread linkage in the sync selftest Makefile outside this file.
