# Research: sources/linux/fs/xfs/libxfs/xfs_dir2_leaf.c

## Purpose

`xfs_dir2_leaf.c` implements XFS leaf-format directory operations. In this format, directory names live in one or more data blocks while a single leaf block stores sorted hash entries plus a tail-side `bests` table that records the largest free region in each data block.

The file bridges small block-format directories and larger node-format directories. It converts block directories to leaf form, adds, looks up, removes, and replaces entries in leaf form, trims empty trailing data blocks, and converts back to block or from node to leaf when the directory shrinks.

## Important APIs And Data Structures

- `xfs_dir2_leaf_hdr_from_disk` and `xfs_dir2_leaf_hdr_to_disk` normalize v2 and v3 leaf headers into `struct xfs_dir3_icleaf_hdr`.
- `xfs_dir3_leaf_check_int`, `xfs_dir3_leaf_verify`, `xfs_dir3_leaf_header_check`, `xfs_dir3_leaf1_buf_ops`, and `xfs_dir3_leafn_buf_ops` validate leaf blocks.
- `xfs_dir3_leaf_read`, `xfs_dir3_leafn_read`, and `xfs_dir3_leaf_get_buf` read or create leaf1/leafn buffers.
- `xfs_dir2_block_to_leaf` migrates a block-format directory into data-plus-leaf format.
- `xfs_dir2_leaf_addname`, `xfs_dir2_leaf_lookup`, `xfs_dir2_leaf_removename`, and `xfs_dir2_leaf_replace` are the public leaf-format operations.
- `xfs_dir3_leaf_find_entry`, `xfs_dir3_leaf_compact`, and `xfs_dir3_leaf_compact_x1` manage stale leaf entries.
- `xfs_dir2_leaf_search_hash` performs binary search over sorted hash entries.
- `xfs_dir2_leaf_trim_data` removes trailing empty data blocks.
- `xfs_dir2_node_to_leaf` collapses a one-leaf node directory back to leaf form.

Central structures are `xfs_dir2_leaf`, `xfs_dir3_leaf`, `xfs_dir2_leaf_entry`, `xfs_dir2_leaf_tail`, and the in-core `xfs_dir3_icleaf_hdr`.

## Control Flow

Leaf block reads verify checksum and structure, then caller-specific owner checks run in `xfs_dir3_leaf_read` or `xfs_dir3_leafn_read`. Header decoding is always done after magic verification to avoid debug assertions on corrupt blocks.

`xfs_dir2_block_to_leaf` grows the directory to allocate the leaf block, initializes it as leaf1, copies block leaf entries into the new leaf, turns the old block leaf/tail area into data free space, changes the old block magic to data format, seeds the leaf tail `bestcount` and `bests[0]`, and logs all changed regions.

`xfs_dir2_leaf_addname` reads the leaf block, finds the hash insertion point, tries to place same-hash names in the same data block when space permits, otherwise scans the `bests` table or allocates a new data block. It may compact stale leaf entries or convert to node form if the leaf block cannot fit the new index entry and any needed bests-table growth. Once space is chosen, it consumes data-block free space, writes the data entry, updates the `bests` table, inserts a sorted leaf entry, and logs leaf/data changes.

Lookup uses `xfs_dir2_leaf_lookup_int`: binary-search by hash, iterate matching hash values, read data blocks as needed, compare names with case-insensitive support, and return the data buffer for exact or acceptable case matches.

Remove marks the leaf entry stale, frees the data entry, updates the data block and `bests` table, optionally removes an empty data block, compacts trailing bests entries, and calls `xfs_dir2_leaf_to_block` to attempt shrinkage to block form.

`xfs_dir2_node_to_leaf` checks that a node directory has only one leafn block, removes extra trailing free blocks, reads the free-space block, verifies that leaf entries plus free entries fit in leaf1 form, copies the free table into the leaf tail, converts the leaf magic, removes the free block, and then tries leaf-to-block conversion.

## Dependencies

This file depends on data-block helpers from `xfs_dir2_data.c`, node conversion helpers from `xfs_dir2_node.c`, block conversion helpers, directory geometry, bmap growth/shrink routines, transaction buffer logging, buffer verifiers, and tracing. It also relies on name comparison and case-insensitive result handling through dir2 helper APIs.

## Integration Points

Leaf format is the transition point between compact block directories and scalable node directories. It calls `xfs_dir2_leaf_to_node` when one leaf block no longer has enough room, and node code calls `xfs_dir2_node_to_leaf` when a directory shrinks. Add/remove paths integrate with `xfs_dir2_data_use_free`, `xfs_dir2_data_make_free`, and `xfs_dir2_data_freescan` to keep data blocks consistent.

## Risks

Stale-entry accounting is delicate: `count`, `stale`, insertion indexes, and log ranges must remain synchronized after compaction and insertion. The `bests` table grows from the end of the leaf block toward entries, so overlap checks and memmoves are high-risk. Format conversion must update magic values, buffer ops, buffer log types, and free-space summaries together. Case-insensitive lookup keeps a candidate data buffer while searching for exact matches, which makes buffer lifetime mistakes easy.

## Test And Build Signals

Build signals include successful resolution of both leaf1 and leafn buffer ops and cross-file prototypes in `xfs_dir2_priv.h`. Runtime signals should cover adds that reuse same-hash blocks, leaf compaction with stale entries, conversion from block to leaf, conversion from leaf to node, removal-driven conversion back to block, metadata crc verification, and case-insensitive lookup behavior. Corruption tests should exercise bad hash ordering, stale counts, `bests` mismatch, owner mismatch, and leaf/data pointer inconsistency.
