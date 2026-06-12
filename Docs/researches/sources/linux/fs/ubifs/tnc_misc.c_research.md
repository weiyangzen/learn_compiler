# Research: sources/linux/fs/ubifs/tnc_misc.c

## Purpose
`tnc_misc.c` contains shared TNC helpers that do not form a separate subsystem: tree traversal, zbranch binary search, subtree destruction, znode loading from flash, index-node validation, and leaf-node reads through TNC zbranches.

## Important APIs and Data Structures
- `ubifs_tnc_levelorder_next()` implements level-order traversal and is used by the shrinker.
- `ubifs_search_zbranch()` performs binary search within one znode and returns either exact match or closest-left slot.
- `ubifs_tnc_postorder_first()` and `ubifs_tnc_postorder_next()` implement postorder traversal for freeing subtrees.
- `ubifs_destroy_tnc_subtree()` and `ubifs_destroy_tnc_tree()` free znode trees and adjust clean znode counters.
- `ubifs_load_znode()` allocates a znode, reads/validates an on-flash index node, attaches it to a parent branch, and increments clean counters.
- `ubifs_tnc_read_node()` reads and validates a leaf node referenced by a zbranch.
- Internal `read_znode()` validates branch bounds, key types, target lengths, hash, and key order for an index node.

## Control Flow
Traversal helpers operate on already loaded znodes and ignore the leaf-node cache. Level-order traversal walks across siblings at the same level and then descends to lower levels. Postorder traversal descends leftmost first, then returns siblings and parents, allowing children to be freed before parents.

`ubifs_load_znode()` allocates `c->max_znode_sz`, calls `read_znode()` to fill it from media, increments per-filesystem and global clean counters, links it through `zbr->znode`, and records parent, index-in-parent, and access time. Failure frees the allocation and returns an error pointer.

`read_znode()` reads an index node with `ubifs_read_node()`, checks its hash against the parent branch, copies child branches into the znode, verifies each branch references the main area with aligned offsets and legal lengths, validates key types, validates leaf target length ranges for level-zero znodes, and checks nondecreasing key order with equal keys allowed only for hashed keys.

`ubifs_tnc_read_node()` reads a leaf node, using a write buffer if the target LEB is currently buffered, verifies the node key matches the zbranch key, and checks the stored hash.

## Dependencies
This file depends on core TNC structures and flags, key helpers, UBIFS node read and write-buffer read helpers, node hash verification, znode child lookup helpers, allocation, atomics, and shrinker-visible `ubifs_clean_zn_cnt`.

The validation logic depends on geometry fields in `struct ubifs_info`: `main_first`, `leb_cnt`, `leb_size`, `fanout`, `ranges`, `max_idx_node_sz`, and key format/hash behavior.

## Integration Points
`tnc.c` uses `ubifs_search_zbranch()`, `ubifs_load_znode()`, and `ubifs_tnc_read_node()` for all major lookup and mutation paths. `shrinker.c` uses level-order traversal and subtree destruction. `tnc_commit.c` and close paths use destruction helpers for cleanup. The mount and replay paths indirectly depend on `read_znode()` validation when they first load index tree nodes.

## Risks
- `read_znode()` is a major corruption boundary. Missing a bounds, length, hash, or ordering check can allow malformed on-flash index nodes into the live TNC.
- Clean znode counters are updated when loading and destroying znodes; imbalance breaks shrinker behavior and module-exit assertions.
- Traversal helpers assume parent/iip links are coherent. Mutating the tree without maintaining those fields can cause invalid traversal or freeing.
- `ubifs_tnc_read_node()` must account for write buffers. Reading directly from flash when a node is still buffered would return stale or missing data.
- The scan accepts equal adjacent keys only for hashed keys; key-format changes must preserve that invariant.

## Test and Build Signals
- Build coverage comes from normal UBIFS compilation.
- Corruption tests should feed bad index nodes: invalid fanout, invalid level, out-of-range branch LEBs/offsets, bad lengths, bad key types, bad hashes, and wrong key order.
- Reclaim/close tests should load and destroy znodes, verifying clean counter balance.
- Write-buffer tests should read leaf nodes that overlap journal heads and confirm fresh buffered data is returned.
- Lookup tests should cover exact, closest-left, and less-than-leftmost binary-search outcomes.
