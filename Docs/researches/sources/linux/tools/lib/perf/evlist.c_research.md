# Research: sources/linux/tools/lib/perf/evlist.c

## Purpose
Implements libperf event-list management: adding evsels, propagating CPU/thread maps, opening/closing events, ID hashing, pollfd management, mmap setup, grouping, and system-wide conversion.

## Important APIs/Data Structures
Uses `struct perf_evlist` from `internal/evlist.h`, `struct perf_evsel`, `struct perf_mmap`, fdarray, hlist sample-ID buckets, and callback table `struct perf_evlist_mmap_ops`. Public functions include `perf_evlist__new/delete`, `perf_evlist__set_maps`, `perf_evlist__open/close`, `enable/disable`, `poll`, `mmap/munmap`, `next_mmap`, `set_leader`, `nr_groups`, and `go_system_wide`.

## Control Flow
Initialization creates an empty list, fdarray, and ID hash buckets. Map propagation fills missing PMU/user CPU maps, handles any-CPU and requires-CPU cases, removes evsels with empty maps, assigns thread maps, and builds `all_cpus`. Open iterates evsels and rolls back on failure. Mmap computes the number of mmap buffers, allocates sample IDs, maps per-thread or per-CPU layouts, shares output fds with `PERF_EVENT_IOC_SET_OUTPUT`, registers pollfds, and records event IDs.

## Dependencies
Depends on perf evsel/cpumap/threadmap/mmap internals, fdarray, list/hash helpers, `poll`, `fcntl`, `ioctl`, and global `page_size`.

## Integration Points
Central coordinator for libperf sessions. It bridges CPU/thread selection, event file descriptors, mmap rings, and sample ID lookup.

## Risks
Map propagation mutates and may remove evsels. Mmap accounting must match pollfd and refcount lifetimes. Group read format assumptions affect legacy ID lookup. Any-CPU semantics interact with system-wide and per-thread layouts.

## Test/Build Signals
Tests should cover map propagation modes, open rollback, leader grouping, ID hash population, pollfd filtering, mmap per-thread/per-CPU layouts, overwrite maps, and system-wide evsels.
