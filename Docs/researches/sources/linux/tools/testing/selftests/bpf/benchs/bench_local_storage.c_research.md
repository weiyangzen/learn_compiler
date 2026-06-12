# Research: sources/linux/tools/testing/selftests/bpf/benchs/bench_local_storage.c

## Purpose
Benchmarks BPF task local-storage lookup cache behavior and compares it with a prepopulated hash-map control.

## Important APIs/data structures
`args.nr_maps` and `args.hashmap_nr_keys_used` configure map count and hash key range. `ctx` stores the `local_storage_bench` skeleton and selected array-of-maps. The file exports three `struct bench` instances: sequential local storage get, interleaved local storage get, and hashmap control.

## Control flow
`validate()` enforces one producer, no consumers, at most 1000 maps, and hash keys within `HASHMAP_SZ`. Setup opens the skeleton, selects either `array_of_local_storage_maps` or `array_of_hash_maps`, stores mode flags in rodata, loads the object, creates inner maps, optionally prepopulates hash maps, inserts inner map fds into the map-in-map, and attaches `get_local`. The producer repeatedly triggers `getpgid`; measurement drains `hits` and `important_hits`.

## Dependencies
Uses libbpf map creation and skeleton APIs, `test_btf.h` for BTF-related map creation context, `bench.h` for runner state, and BPF program rodata/bss fields from `local_storage_bench.skel.h`.

## Integration points
Names `local-storage-cache-seq-get`, `local-storage-cache-int-get`, and `local-storage-cache-hashmap-control` are consumed by the benchmark runner and `run_bench_local_storage.sh`.

## Risks
Prepopulating up to 4,194,304 hash entries is expensive and may dominate setup. Local storage map count must stay in sync with the BPF-side array. The benchmark intentionally models a cache cliff, so interleaving policy changes in the BPF program alter the signal.

## Test/build signals
Successful runs produce local-storage report fields for hits throughput, hits latency, and important hits. Build requires the generated local-storage skeleton and libbpf support for map-in-map and task-storage maps.
