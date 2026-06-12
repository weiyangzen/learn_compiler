# Research: sources/linux/tools/lib/perf/evsel.c

## Purpose
Implements libperf event selector lifecycle and operations around `perf_event_open` file descriptors, mmap buffers, reads, ioctls, filters, and sample ID storage.

## Important APIs/Data Structures
Uses `struct perf_evsel`, `struct perf_event_attr`, `struct perf_counts_values`, `struct perf_sample_id`, `struct perf_sample_id_period`, `xyarray` fd/mmap/sample grids, CPU maps, and thread maps. Public functions include `perf_evsel__new/delete`, `open/close`, `mmap/munmap`, `read`, `enable/disable`, `apply_filter`, `alloc_id/free_id`, and accessors.

## Control Flow
Initialization copies event attributes and sets the evsel as its own leader. Open fills missing maps with static any-CPU/dummy-thread maps, allocates fd arrays, gets leader group fds for grouped events, and calls `perf_event_open` for each CPU/thread pair. Mmap allocates one `perf_mmap` per fd. Read computes expected read size from `read_format`, handles group format specially, optionally reads self from mmap, otherwise reads fd data and adjusts output values. Ioctl helpers run per CPU/thread. Sample ID period storage uses hash buckets for per-thread inherited reads.

## Dependencies
Uses syscall `__NR_perf_event_open`, ioctl constants, mmap internals, `readn`, list/hash helpers, xyarray, zalloc, and perf public headers.

## Integration Points
Managed by `evlist.c` but can also be used directly for single events. It is the low-level owner of event fds.

## Risks
Static fallback maps are shared and never freed. Group fd ordering requires leaders to be opened first. Read buffer sizing must match kernel format. Mmap and fd arrays must be freed before `perf_evsel__exit`.

## Test/Build Signals
Tests should cover open failures, grouped events, read formats including ID/lost/group/time fields, mmap read-self fallback, enable/disable/filter ioctls, sample ID allocation, per-thread period storage, and cleanup assertions.
