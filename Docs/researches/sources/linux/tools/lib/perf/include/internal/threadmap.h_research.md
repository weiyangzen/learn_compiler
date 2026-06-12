# Research: sources/linux/tools/lib/perf/include/internal/threadmap.h

## Purpose
Defines libperf's internal thread map layout for mapping perf events to process/thread IDs.

## Important APIs/Data Structures
`struct thread_map_data` stores a `pid_t pid` and optional command string `comm`. `struct perf_thread_map` stores a refcount, number of entries, `err_thread`, and a flexible array of thread entries. Declares `perf_thread_map__realloc`.

## Control Flow
No behavior is implemented here. The layout supports resizing a thread map and reference-counted sharing between evlists and evsels.

## Dependencies
Includes `linux/refcount.h`, `sys/types.h`, and `unistd.h`.

## Integration Points
Used by `evlist.c` and `evsel.c` through public thread map APIs outside this source list. Event opening indexes `threads->map[thread].pid` and uses `threads->nr` for fd grid dimensions.

## Risks
Flexible-array resizing must preserve `comm` ownership and refcount semantics. `err_thread` interpretation depends on implementation outside this file. Direct users must not outlive or mutate shared maps unsafely.

## Test/Build Signals
Tests should cover reallocation growth/shrink behavior, pid preservation, comm cleanup, refcount interactions, dummy thread maps, and evsel fd allocation dimensions based on `nr`.
