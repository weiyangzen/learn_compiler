# Research: sources/linux/tools/testing/selftests/bpf/map_tests/htab_map_batch_ops.c

## Purpose
Tests batch lookup, delete, and lookup-and-delete operations for hash and per-CPU hash BPF maps.

## Important APIs/data structures
Uses `map_batch_update`, `map_batch_verify`, `__test_map_lookup_and_delete_batch`, `htab_map_batch_ops`, `htab_percpu_map_batch_ops`, and `test_htab_map_batch_ops`. Per-CPU values use `BPF_DECLARE_PERCPU` and `bpf_percpu`.

## Control flow
The test creates a hash or percpu hash map, checks empty lookup/delete behavior, populates entries, tests zero-count and full-count operations, verifies map emptiness, then loops over step sizes for lookup, delete, and lookup-and-delete batch APIs while validating all returned data.

## Dependencies
Uses libbpf map batch APIs, `bpf_util.h`, `test_maps.h` checks, and possible CPU count helpers.

## Integration points
Part of the map tests suite via `test_htab_map_batch_ops`.

## Risks
Some step sizes can produce `ENOSPC`, which the test treats as a reason to continue with larger steps. Per-CPU layout and errno behavior are kernel ABI-sensitive.

## Test/build signals
Prints `test_htab_map_batch_ops:PASS` and `test_htab_percpu_map_batch_ops:PASS` when both variants pass.
