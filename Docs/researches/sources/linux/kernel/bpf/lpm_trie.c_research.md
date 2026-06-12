# Research: sources/linux/kernel/bpf/lpm_trie.c

## Purpose
This file implements `BPF_MAP_TYPE_LPM_TRIE`, a longest-prefix-match map suitable for IP prefixes and other big-endian bit-string keys. It stores prefixes in an RCU-protected binary trie and returns the value associated with the most specific matching non-intermediate node.

## Important APIs/Data Structures
The main structures are `struct lpm_trie`, containing the embedded `struct bpf_map`, RCU root pointer, `struct bpf_mem_alloc`, entry count, key sizing fields, and `rqspinlock_t`; and `struct lpm_trie_node`, containing two RCU children, prefix length, flags, and flexible data/value storage. `LPM_TREE_NODE_FLAG_IM` marks synthetic intermediate nodes. Map operations are published through `trie_map_ops`.

## Control Flow
Lookup validates `key->prefixlen`, walks from the root under RCU, computes matching prefix length with `__longest_prefix_match()`, records the last real matching node, and follows the next key bit until traversal stops. Update allocates a new node first, locks the trie, finds the insertion slot, and either attaches to an empty slot, replaces an existing exact node, inserts as an ancestor, or creates an intermediate node to split two diverging prefixes. Delete locks the trie, finds an exact real node, and either marks a two-child node intermediate, removes a leaf and possibly its intermediate parent, or promotes a single child. `get_next_key` returns keys in postorder so more specific prefixes appear before less specific prefixes.

## Dependencies
The implementation depends on BPF map core APIs, BTF map typing, RCU, `rqspinlock_t`, endian helpers, `bpf_mem_alloc`, and generic batch helpers. Efficient prefix comparisons use unaligned 64-bit and 32-bit loads when available.

## Integration Points
The verifier and syscall layer discover the map via `trie_map_ops`. The map supports syscall and in-program lookup/update/delete paths, generic batch operations, BTF ID reporting, and `bpf_map_meta_equal()` for map-in-map compatibility.

## Risks
Trie correctness depends on maintaining intermediate-node invariants and `n_entries` counts across allocation failures. Prefix math assumes big-endian key bytes and bounded key sizes. Lock acquisition can return busy errors from `raw_res_spin_lock_irqsave()`. Deletion and replacement use RCU freeing, so stale readers must only observe safe nodes.

## Test/Build Signals
Build signals include `CONFIG_BPF_SYSCALL`, BTF ID generation, and `bpf_mem_alloc` symbols. Runtime tests should cover IPv4/IPv6-style lookups, overlapping prefixes, `BPF_NOEXIST`/`BPF_EXIST`, delete compaction, postorder `get_next_key`, max prefix validation, and memory usage accounting.
