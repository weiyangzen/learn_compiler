# Research: sources/linux/tools/testing/selftests/bpf/map_tests/lpm_trie_map_batch_ops.c

## Purpose

`lpm_trie_map_batch_ops.c` verifies batch update, lookup, and delete operations for LPM trie maps. It focuses on IPv4 /32 keys and confirms that batched traversal returns every inserted key/value pair across different step sizes.

## Important APIs and Data Structures

`struct test_lpm_key` stores a prefix length and `struct in_addr` IPv4 key. `map_batch_update()` builds keys `192.168.1.1` through `192.168.1.10` and calls `bpf_map_update_batch()`. `map_batch_verify()` checks that returned addresses match their integer values. The main test uses `bpf_map_lookup_batch()`, `bpf_map_delete_batch()`, and `bpf_map_get_next_key()`.

## Control Flow

`test_lpm_trie_map_batch_ops()` creates a no-prealloc LPM trie with ten entries, allocates key/value/visited arrays, and then loops over step sizes from 1 to 9. For each step it repopulates the map, drains entries with repeated lookup-batch calls, verifies all entries, deletes entries in batches of the same step size, and asserts that the map is empty by expecting `ENOENT` from `bpf_map_get_next_key()`.

## Dependencies

The file depends on libbpf map batch APIs, Linux BPF UAPI types, IPv4 conversion helpers from `<arpa/inet.h>`, and `test_maps.h` for `CHECK`. It requires kernel support for batch operations on LPM trie maps.

## Integration Points

The exported entry point `test_lpm_trie_map_batch_ops()` is consumed by the BPF map selftest runner. It complements the basic LPM trie tests by covering the batch syscall paths rather than only single-element operations.

## Risks

The verification assumes every key encodes its value in the final IPv4 octet. Batch iteration order is not fixed, so the test only verifies returned pairs and total count. Error handling is sensitive to `errno`, especially distinguishing end-of-iteration `ENOENT` from real lookup or delete failures.

## Test and Build Signals

Build requires libbpf headers with batch map APIs. Runtime success is `test_lpm_trie_map_batch_ops:PASS`; failures show as allocation errors, wrong total entry counts, key/value mismatches, delete-batch errors, or a non-empty map after deletion.
