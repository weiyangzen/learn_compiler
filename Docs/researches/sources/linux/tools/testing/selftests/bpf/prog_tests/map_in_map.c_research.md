# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/map_in_map.c

## Purpose
Tests map-in-map access safety during concurrent inner-map replacement and verifies supported update/delete semantics for hash-of-maps variants.

## Important APIs/data structures
Uses `access_map_in_map.skel.h`, `update_map_in_htab.skel.h`, `pthread_barrier_t`, `thread_ctx`, `bpf_map_create`, `bpf_map_update_elem`, `bpf_map_delete_elem`, `bpf_map_lookup_and_delete_elem`, and `bpf_map_lookup_and_delete_batch`.

## Control flow
Access subtests load one selected program and map, attach the skeleton, then start two threads: one repeatedly replaces the inner map in the outer map, while the other triggers BPF access through `SYS_getpgid`; a barrier coordinates each iteration. Update subtests create inner maps and test add/delete, overwrite, unsupported lookup-and-delete, and batched lookup-and-delete for preallocated and non-preallocated outer hash maps.

## Dependencies
Requires pthreads, generated skeletons, tracing/syscall trigger, and map-in-map kernel support.

## Integration points
Combines concurrent userspace map updates with BPF-side map-in-map lookups, targeting inner map lifetime and synchronization.

## Risks
The race test is intentionally concurrency-sensitive but only loops four times. Thread startup uses busy wait on plain integers. Expected `-ENOTSUPP` for lookup-and-delete is part of the map-of-maps API contract.

## Test/build signals
Passing signals include no thread update errors, successful add/delete/overwrite operations, `-ENOTSUPP` for single lookup-delete, and successful or `-ENOENT` batched delete with expected count.
