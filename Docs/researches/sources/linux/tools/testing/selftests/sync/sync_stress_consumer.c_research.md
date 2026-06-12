# Research: sources/linux/tools/testing/selftests/sync/sync_stress_consumer.c

## Purpose
`sync_stress_consumer.c` is a multi-producer/single-consumer stress test for sw_sync. It verifies that many producer timelines can be merged and used to coordinate progress with one consumer timeline over thousands of iterations.

## Important APIs/Data Structures
The file defines `test_consumer_stress_multi_producer_single_consumer()`, a shared `test_data_mpsc` struct containing iteration count, thread count, counter, consumer timeline, producer timelines, and mutex, plus static producer and consumer routines. `busy_wait_on_fence()` polls fence status as an alternate wait path.

## Control Flow
Five producer threads repeatedly create fences on the consumer timeline and wait until the consumer releases that iteration. After waiting, each producer increments a protected counter and advances its own timeline. The consumer loop creates one fence per producer timeline for each iteration, merges them, waits until all producers have advanced, validates the counter equals `threads * iteration`, then increments the consumer timeline to release producers for the next iteration.

## Dependencies
It depends on pthreads, sync helper APIs, sw_sync debugfs, and kselftest assertions. The test can consume many file descriptors and explicitly warns about fd limits.

## Integration Points
The test is run by `sync_test.c` as a stress case after basic merge/wait validation. It exercises both `sync_wait()` and status-count busy waiting.

## Risks
The producer wait-mode condition uses `(iterations + id) % 8`, which is constant per producer rather than varying per iteration. The function creates large numbers of fences and may fail on systems with low `RLIMIT_NOFILE`. Early assertion returns inside threads do not directly propagate through `pthread_join()`.

## Test/Build Signals
Pass requires stable synchronization over `1 << 12` iterations and five producers. Failures usually indicate fd exhaustion, broken merge semantics, or timeline ordering problems under concurrency.
