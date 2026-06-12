# Research: sources/linux/tools/testing/selftests/bpf/map_tests/map_in_map_batch_ops.c

## Purpose

`map_in_map_batch_ops.c` verifies batch operations on map-in-map types. It covers `BPF_MAP_TYPE_ARRAY_OF_MAPS` and `BPF_MAP_TYPE_HASH_OF_MAPS` as outer maps, with array and hash maps as inner maps, and validates that fetched inner map IDs correspond to usable inner maps.

## Important APIs and Data Structures

`OUTER_MAP_ENTRIES` fixes the test size at ten. `create_inner_maps()` builds inner maps and stores each map's kernel ID as key 0's value. `create_outer_map()` uses `bpf_map_create_opts.inner_map_fd` to define the inner-map template. `fetch_and_validate()` drives `bpf_map_lookup_batch()` and `bpf_map_lookup_and_delete_batch()`, while `validate_fetch_results()` resolves IDs through `bpf_map_get_fd_by_id()`.

## Control Flow

`_map_in_map_batch_ops()` allocates outer keys and inner fd arrays, creates inner maps, creates the outer map, populates it with `bpf_map_update_batch()`, and then fetches entries with batch sizes 5 and 10. Hash-of-maps also exercises lookup-and-delete batch. Array-of-maps can be run with an intentional hole to verify array iteration does not return an unpopulated key as valid content.

## Dependencies

The file depends on libbpf map creation and batch APIs, Linux BPF map-in-map support, `bpf_map_get_info_by_fd()`, `bpf_map_get_fd_by_id()`, and `test_maps.h` diagnostics. It uses standard C allocation and fd cleanup.

## Integration Points

The exported entry points `test_map_in_map_batch_ops_array()` and `test_map_in_map_batch_ops_hash()` are consumed by the map selftest runner. They exercise kernel map-in-map batch handling and ID-to-fd lookup behavior from user space.

## Risks

The test assumes map IDs remain resolvable while the original inner fds are open. Batch lookup count handling differs between hash and array maps, so the retry path for `ENOSPC` is important. Holes are meaningful for array-of-maps and could mask bugs if expected counts are computed incorrectly.

## Test and Build Signals

Passing signals include successful creation of all inner and outer maps, batch update success, exact expected fetch counts, successful ID resolution, matching inner map stored values, and PASS messages for array/hash combinations. Failures commonly appear as batch `errno` mismatches or stale/unresolvable map IDs.
