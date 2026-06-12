# Research: sources/linux/tools/lib/perf/include/internal/mmap.h

## Purpose
Defines libperf's internal perf-event mmap ring buffer state and operations.

## Important APIs/Data Structures
`PERF_SAMPLE_MAX_SIZE` documents a 16-bit sample size limit. `struct perf_mmap` stores mmap base, mask, fd, CPU, refcount, read cursors, overwrite mode, flush state, unmap callback, temporary event copy buffer, and linked-list `next`. `struct perf_mmap_param` carries protection flags and mask. Declares mmap lifecycle, refcount, head read, mmap length, and self-read helpers.

## Control Flow
Only type declarations are present. Implementations map perf event ring buffers, manage shared references, read ring heads, and optionally read counter values from mmap pages.

## Dependencies
Includes compiler, refcount, Linux types, bool, and internal cpumap headers.

## Integration Points
Used by `evsel.c` for per-fd maps and by `evlist.c` for shared output mmap layouts and polling.

## Risks
Refcounting is central because multiple fds can share one mmap via `PERF_EVENT_IOC_SET_OUTPUT`. Cursor and overwrite fields must align with kernel perf ring buffer semantics. `event_copy` sizing must respect sample limits.

## Test/Build Signals
Tests should cover mmap/unmap refcounts, shared outputs, overwrite and forward modes, head reading, self-read counter paths, and unmap callback behavior.
