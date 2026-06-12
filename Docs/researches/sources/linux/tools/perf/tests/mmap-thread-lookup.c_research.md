# Research: sources/linux/tools/perf/tests/mmap-thread-lookup.c

## Purpose
This file tests that synthesized mmap events for multiple threads can be resolved through each thread's map set.

## Important APIs/data structures
Local state is `struct thread_data` containing pthread ID, TID, mmap pointer, and readiness pipe. Important APIs are `mmap()`, `pthread_create()`, `perf_event__synthesize_threads()`, `perf_event__synthesize_thread_map()`, `perf_event__process()`, `machine__new_host()`, `machine__findnew_thread()`, and `thread__find_map()`.

## Control flow
The test creates four threads including the main thread. Each thread maps one executable anonymous page and records its TID and address. `mmap_events()` runs either global thread synthesis or process-thread-map synthesis into a host machine, destroys the threads, then for each recorded TID looks up an address inside the mapped page through `thread__find_map()`.

## Dependencies
It depends on pthreads, anonymous executable mappings, synthetic event generation, host machine state, and page-size information from internal lib support.

## Integration points
The suite is `DEFINE_SUITE("Lookup mmap thread", mmap_thread_lookup)`. It protects synthetic mmap generation used when perf initializes thread/map state for existing processes.

## Risks
The test depends on thread synchronization through pipes so synthesis happens after all mappings exist. It uses executable anonymous mappings, which may be constrained by platform security policy. The global `go_away` flag is a simple shared variable without explicit atomic semantics.

## Test/build signals
The test runs both synthesis methods and fails if any thread's recorded mapping cannot be found. Debug output prints TIDs and mapping addresses when verbose.
