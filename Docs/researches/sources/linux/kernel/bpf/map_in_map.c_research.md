# Research: sources/linux/kernel/bpf/map_in_map.c

## Purpose
This file provides shared support for BPF map-in-map types. It creates immutable metadata snapshots of inner maps, compares future inner maps against that metadata, converts user fds to referenced `struct bpf_map *` values, releases inner references, and exposes inner map IDs to syscall lookup.

## Important APIs/Data Structures
Important functions are `bpf_map_meta_alloc()`, `bpf_map_meta_free()`, `bpf_map_meta_equal()`, `bpf_map_fd_get_ptr()`, `bpf_map_fd_put_ptr()`, and `bpf_map_fd_sys_lookup_elem()`. The important data structure is a metadata-only `struct bpf_map`, with array maps optionally represented by a larger `struct bpf_array` snapshot because verifier paths need `index_mask`, `elem_size`, and speculation bypass metadata.

## Control Flow
`bpf_map_meta_alloc()` obtains the inner map from a user fd, rejects nested map-in-map, checks that the inner ops support metadata equality, allocates a metadata object, copies stable map properties, duplicates BTF records, takes a BTF reference, and stores map-type-specific fields for arrays. Updates through outer maps call `bpf_map_fd_get_ptr()`, which obtains a candidate map and accepts it only if `map_meta_equal()` matches the stored metadata. Releases call `bpf_map_fd_put_ptr()`, optionally marking the inner map for deferred RCU or tasks-trace freeing depending on sleepable references before dropping the map reference.

## Dependencies
The file depends on BPF map reference APIs, BTF record duplication/equality, `array_map_ops`, `percpu_array_map_ops`, fd lifetime helpers, and map free semantics.

## Integration Points
Array-of-maps and hash-of-maps implementations use these helpers to validate and store inner map pointers. The verifier relies on the inner metadata to type-check map value access. Syscall lookup uses `bpf_map_fd_sys_lookup_elem()` to return the inner map ID rather than a raw pointer.

## Risks
The equality check intentionally excludes runtime fields, so all fields relevant to verifier safety must be represented in metadata or BTF record equality. BTF record duplication is tied to the same BTF object, and violating that assumption would make record field pointers unsafe. Deferred release flags must reflect sleepable program ownership to avoid freeing while programs may still access the inner map.

## Test/Build Signals
Build signals are availability of BTF record helpers and array map symbols. Runtime tests should cover rejected nested maps, unsupported inner map ops, successful and failed metadata matches, BTF-record mismatch, array metadata preservation, and inner map ID lookup.
