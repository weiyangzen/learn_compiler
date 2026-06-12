# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/bloom_filter_map.c

## Purpose

`bloom_filter_map.c` tests BPF bloom filter map creation, update/lookup behavior, invalid argument handling, use from BPF programs, and use as an inner map.

## Important APIs and Data Structures

The test uses `BPF_MAP_TYPE_BLOOM_FILTER`, `bpf_map_create()`, `bpf_map_update_elem()`, `bpf_map_lookup_elem()`, and the `bloom_filter_map.skel.h` skeleton. Helpers include `test_fail_cases()`, `test_success_cases()`, `setup_progs()`, `test_inner_map()`, and `check_bloom()`.

## Control flow

`test_bloom_filter_map()` first validates invalid create/update cases and a simple successful map case. It then opens and loads the skeleton, populates a random-data map and bloom map with random values, creates an inner bloom filter map for an outer map slot, attaches BPF programs that check bloom behavior, triggers them through `SYS_getpgid`, validates `skel->bss->error == 0`, deletes the inner map, and cleans up.

## Dependencies

The file depends on libbpf map APIs, generated bloom filter skeletons, syscall triggering, `test_progs.h`, and kernel support for bloom filter maps including map-in-map use. NUMA options are used when available.

## Integration points

This prog test bridges user-space map API validation and BPF-side bloom filter lookup behavior. It also verifies that bloom filter maps can participate in outer map definitions.

## Risks

Bloom filters are probabilistic, so BPF-side validation must account for expected false-positive behavior in the paired BPF program. Random input makes value coverage broad but non-deterministic. Invalid flag expectations are strict and tied to kernel API policy.

## Test and Build Signals

Passing signals include expected failures for invalid key/value/max_entries/flags, successful map update and lookup for valid maps, successful skeleton load, zero BPF-side error counters, and successful deletion of an inner bloom filter map from the outer map.
