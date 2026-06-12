# Research: sources/linux/tools/testing/selftests/bpf/map_tests/array_map_batch_ops.c

## Purpose
Tests batch lookup/update operations for array and per-CPU array BPF maps.

## Important APIs/data structures
Uses `map_batch_update`, `map_batch_verify`, `__test_map_lookup_and_update_batch`, `array_map_batch_ops`, `array_percpu_map_batch_ops`, and `test_array_map_batch_ops`. `nr_cpus` controls per-CPU value layout.

## Control flow
The test creates an array or percpu array map, allocates keys/values/visited arrays, batch-updates all entries, repeatedly batch-lookups using step sizes from 1 to max entries, verifies key/value relationships and visitation, then frees resources. The public test runs both normal and percpu variants.

## Dependencies
Uses libbpf `bpf_map_create`, `bpf_map_update_batch`, `bpf_map_lookup_batch`, `libbpf_num_possible_cpus`, and `test_maps.h` `CHECK` macros.

## Integration points
Part of the map test suite invoked through `test_array_map_batch_ops`.

## Risks
Per-CPU value buffer sizing must match possible CPU count. Exact errno expectations depend on batch API behavior.

## Test/build signals
Prints `test_array_map_batch_ops:PASS` and `test_array_percpu_map_batch_ops:PASS` when both variants pass.
