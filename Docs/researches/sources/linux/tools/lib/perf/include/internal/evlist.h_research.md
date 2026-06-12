# Research: sources/linux/tools/lib/perf/include/internal/evlist.h

## Purpose
Defines libperf's internal event-list structure, mmap callback interface, iteration macros, and private helper declarations.

## Important APIs/Data Structures
`struct perf_evlist` stores list entries, CPU/thread map state, mmap counts and pointers, fdarray poll data, and sample-ID hash buckets. `struct perf_evlist_mmap_ops` supplies callbacks for mmap allocation/indexing/mapping. Iteration macros cover forward, reverse, and safe traversal. Helper declarations include pollfd management, mmap ops, lifecycle init/exit, ID registration, ID hash reset, leader setup, and system-wide conversion.

## Control Flow
The header provides inline `perf_evlist__first` and `perf_evlist__last` list accessors plus iteration macro expansions; substantive control flow is in `evlist.c`.

## Dependencies
Depends on Linux list helpers, fdarray, internal cpumap/evsel definitions, and perf mmap types.

## Integration Points
Shared between libperf internals implementing event orchestration and public wrappers declared in `perf/evlist.h` outside this subset.

## Risks
`perf_evlist__first/last` assume non-empty lists. Hash bucket count affects sample-ID lookup distribution. Mmap callback contracts must maintain refcount and pollfd invariants.

## Test/Build Signals
Compile tests should cover all macro users. Runtime signals come from evlist tests for iteration, deletion during safe traversal, ID hashing, mmap callback paths, and leader/group setup.
