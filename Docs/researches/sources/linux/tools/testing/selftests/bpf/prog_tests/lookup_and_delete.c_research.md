# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/lookup_and_delete.c

## Purpose
Validates `bpf_map__lookup_and_delete_elem()` for hash, percpu hash, LRU hash, and LRU percpu hash maps. It also verifies LRU replacement behavior after BPF-triggered inserts.

## Important APIs/data structures
Uses `test_lookup_and_delete.skel.h`, map types `BPF_MAP_TYPE_HASH`, `BPF_MAP_TYPE_PERCPU_HASH`, `BPF_MAP_TYPE_LRU_HASH`, and `BPF_MAP_TYPE_LRU_PERCPU_HASH`. Constants include `START_VALUE`, `NEW_VALUE`, and `MAX_ENTRIES`. Helper `setup_prog()` changes the skeleton map type and max entries before load.

## Control flow
Each subtest loads a skeleton with the target map type, fills map contents, performs lookup-and-delete, and confirms deleted entries are gone. LRU variants trigger a tracepoint program through `SYS_getpgid` to insert key `3`, then verify key `3` is returned and key `1` was evicted. Per-CPU variants validate all or exactly one CPU value depending on operation path.

## Dependencies
Requires possible CPU count from `bpf_num_possible_cpus`, the lookup/delete libbpf API, and tracepoint attach support in the skeleton.

## Integration points
The test spans userspace map syscalls, libbpf typed map wrappers, and a BPF program that mutates map contents during a syscall trigger.

## Risks
Per-CPU buffer sizing must track CPU count. LRU behavior assumptions rely on the deterministic small-map setup. Tracepoint attachment is required for LRU insertion.

## Test/build signals
Passing signals include successful lookup-and-delete operations, subsequent `bpf_map_lookup_elem` failures for deleted keys, correct per-CPU values, and expected LRU eviction of key `1`.
