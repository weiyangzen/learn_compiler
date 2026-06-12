# Research: sources/linux/tools/testing/selftests/bpf/map_tests/map_percpu_stats.c

## Purpose

`map_percpu_stats.c` stress-tests BPF map accounting, especially per-CPU memory usage and current element counts. It exercises hash, percpu hash, preallocated hash, LRU hash variants, hash-of-maps, and per-CPU value-size limits.

## Important APIs and Data Structures

Constants define large map sizes, thread counts, key sizes, and per-CPU unit assumptions. `struct upsert_opts` carries a map fd, type, value pointer, retry policy, and key range into updater threads. Helpers include `map_info()`, `map_count_elements()`, `delete_all_elements()`, `upsert_elements()`, `get_cur_elements()`, and `check_expected_number_elements()`. Skeleton `map_percpu_stats.skel.h` attaches a BPF iterator program to inspect map state.

## Control Flow

Each map-specific wrapper creates a map and calls `__test()`. The core test records map info, deletes existing entries, upserts large key ranges from multiple pthreads, checks element counts through normal key iteration and BPF iterator output, then deletes entries using single-element or batch paths. `map_percpu_stats_map_value_size()` separately probes oversized per-CPU value creation behavior.

## Dependencies

The file depends on libbpf map APIs, BPF iterators, pthreads, `bpf_util.h`, `test_maps.h`, and the generated `map_percpu_stats.skel.h`. It uses kernel map accounting fields exposed by `bpf_obj_get_info_by_fd()` and iterator output parsing.

## Integration Points

`test_map_percpu_stats()` runs the suite of map configurations through the map selftest harness. It connects user-space map mutation with a BPF iterator program that reports current element counts, making it a regression test for both map storage and iterator-visible metadata.

## Risks

Large maps and multi-threaded updates can hit transient `ENOMEM`, so retry behavior is part of the test design. LRU maps may evict elements, making expected counts conditional. Iterator text parsing is sensitive to output format. Per-CPU memory limits depend on architecture and kernel configuration.

## Test and Build Signals

Success is a PASS line for each map variant and no `CHECK` failures while creating maps, updating keys, reading iterator output, and deleting entries. Build requires the BPF iterator skeleton and libbpf features used by `bpf_iter_create()` and `bpf_program__attach_iter()`.
