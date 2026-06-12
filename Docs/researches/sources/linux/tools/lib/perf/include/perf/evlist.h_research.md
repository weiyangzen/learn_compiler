# Research: sources/linux/tools/lib/perf/include/perf/evlist.h

## Purpose

`evlist.h` declares libperf's public event-list API. An evlist owns an ordered collection of event selectors and provides group setup, map assignment, open/close, enable/disable, polling, and mmap traversal operations across the whole collection.

## Important APIs and Data Structures

The header forward-declares `struct perf_evlist`, `struct perf_evsel`, `struct perf_cpu_map`, `struct perf_thread_map`, and `struct perf_mmap`. Core APIs include `perf_evlist__new()`, `perf_evlist__delete()`, `perf_evlist__add()`, `perf_evlist__remove()`, `perf_evlist__next()`, `perf_evlist__set_maps()`, `perf_evlist__open()`, `perf_evlist__close()`, `perf_evlist__enable()`, `perf_evlist__disable()`, `perf_evlist__poll()`, `perf_evlist__filter_pollfd()`, `perf_evlist__mmap()`, `perf_evlist__munmap()`, `perf_evlist__next_mmap()`, `perf_evlist__set_leader()`, and `perf_evlist__nr_groups()`. Iteration macros wrap `next` calls for evsels and mmaps.

## Control Flow

Callers build an evlist, add evsels, optionally call `set_leader`, assign CPU/thread maps, open all events, then enable, poll or read, and finally close/delete. Mmap traversal is separate and can distinguish normal and overwrite buffers through the `overwrite` argument.

## Dependencies

The header depends on `perf/core.h` for `LIBPERF_API` and on `<stdbool.h>`. It uses only forward declarations for maps, selectors, and mmap buffers.

## Integration Points

`test-evlist.c` exercises grouped software counters, thread and CPU map setup, tracepoint mmap reading, and multiplexing through this API. `evsel.h`, `mmap.h`, and `event.h` supply the selector, ring-buffer, and record types manipulated by an evlist.

## Risks

Ordering matters: leaders must be set before opening groups, and map ownership/refcounting must match libperf expectations. Poll filtering and mmap iteration can miss or prematurely release buffers if callers mix overwrite and non-overwrite modes incorrectly.

## Test and Build Signals

`test_evlist()` is the main signal: it opens CPU and thread counters, checks disabled/enabled behavior, reads tracepoint events from mmaps, and validates scaled multiplexed counts stay within a narrow error range. Build success confirms public declarations align with libperf internals.
