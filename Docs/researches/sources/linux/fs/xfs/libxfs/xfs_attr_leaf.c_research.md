# Research: sources/linux/fs/xfs/libxfs/xfs_attr_leaf.c

## Purpose

This file implements XFS attribute shortform helpers and attr leaf block management. It handles on-disk attr leaf header conversion, verification, lookup, add/remove, compaction, splitting, rebalancing, shrinking, leaf-to-node and leaf-to-shortform conversion, list support, and atomic visibility changes via `XFS_ATTR_INCOMPLETE`.

## Important APIs/Data Structures

- `struct xfs_attr3_icleaf_hdr` is the in-core representation of leaf header state: sibling links, magic, entry count, used bytes, first used name/value byte, holes flag, and free maps.
- `xfs_attr3_leaf_hdr_from_disk` and `xfs_attr3_leaf_hdr_to_disk` convert v2/v3 attr leaf headers, including the 64 KiB `firstused` overflow convention.
- `xfs_attr3_leaf_buf_ops` supplies read, write, and structural verification callbacks for attr leaf buffers.
- `xfs_attr3_leaf_read` reads a leaf block, validates owner for CRC filesystems, marks attr fork sickness on corruption, and tags buffers for transaction logging.
- Shortform APIs include `xfs_attr_shortform_create`, `xfs_attr_shortform_add`, `xfs_attr_shortform_replace`, `xfs_attr_sf_removename`, `xfs_attr_shortform_getvalue`, `xfs_attr_shortform_verify`, and `xfs_attr_shortform_to_leaf`.
- Leaf APIs include `xfs_attr3_leaf_create`, `xfs_attr3_leaf_add`, `xfs_attr3_leaf_remove`, `xfs_attr3_leaf_lookup_int`, `xfs_attr3_leaf_getvalue`, and `xfs_attr_leaf_newentsize`.
- Tree growth/shrink helpers include `xfs_attr3_leaf_split`, `xfs_attr3_leaf_to_node`, `xfs_attr3_leaf_rebalance`, `xfs_attr3_leaf_toosmall`, and `xfs_attr3_leaf_unbalance`.
- Visibility helpers `xfs_attr3_leaf_setflag`, `xfs_attr3_leaf_clearflag`, and `xfs_attr3_leaf_flipflags` manipulate incomplete flags and remote metadata for atomic replace/create handling.

## Control Flow

Leaf reads pass through buffer verifiers that check CRCs, block info, header bounds, sorted hash order, entry name/value bounds, remote value block references, and free map sanity. `xfs_attr3_leaf_read` then performs an owner check for CRC-enabled filesystems.

Shortform insertion starts by sizing the name/value tuple and testing whether the inode literal area can contain the expanded attr fork. If it fits, the entry is appended and logged. If it does not fit, `xfs_attr_shortform_to_leaf` copies the shortform data to a temporary buffer, converts the attr fork from local to extents, creates block zero as a leaf, and reinserts all shortform entries in hash order.

Leaf insertion uses `xfs_attr3_leaf_lookup_int` to set `args->index`. `xfs_attr3_leaf_add` checks the free maps for a first-fit region, compacts if holes may recover enough space, and calls `xfs_attr3_leaf_add_work` to insert a sorted entry and local or remote name/value body. Remote values are represented by an incomplete remote entry until remote blocks are allocated and written.

When a leaf is too full, `xfs_attr3_leaf_split` allocates a new leaf, rebalances entries, links the leaves, inserts the new entry in the selected leaf, and returns whether higher-level da-btree splitting must continue. When a single leaf with remote blocks must become a real node tree, `xfs_attr3_leaf_to_node` copies the leaf to a new block and creates block zero as a da node root.

Removal deletes the entry body, coalesces or updates free map entries, compacts the entry array, updates `firstused`/holes, and reports whether the leaf is small enough for possible btree join. Shrink paths test whether all entries are local and small enough to fit shortform, then rebuild shortform data and shrink the inode.

## Dependencies

This file depends on XFS buffer, transaction, inode, bmap, da-btree, attr remote, attr shortform, logging, error tag, health, and trace infrastructure. It uses `xfs_attr_copy_value` and `xfs_attr_match` internally for namespace and parent-pointer aware value matching and retrieval behavior.

## Integration Points

The file is called directly by `xfs_attr.c` for get/set/remove state transitions and by da-btree code for node leaf operations. Buffer verifiers integrate with XFS metadata IO. Conversion helpers coordinate with inode fork sizing, bmap local-to-extents conversion, and da inode grow/shrink functions. Incomplete-flag helpers integrate with remote value IO so crash recovery never exposes partially initialized remote attrs.

## Risks

Leaf free-space accounting is delicate: `firstused`, `usedbytes`, `holes`, sorted entry arrays, and three free map entries must stay consistent across add, remove, compaction, and move operations. The 64 KiB block-size `firstused` encoding requires careful conversion. Atomic replace depends on correctly tracking old and new entry locations through splits and on flipping incomplete flags in the right order. Remote attrs must not be made complete before their value blocks are written. Verifier bugs can either reject recoverable intermediate states or allow corrupt metadata to propagate.

## Test/Build Signals

Important tests include shortform verification, shortform-to-leaf and leaf-to-shortform conversion, leaf insertion with duplicate hash values, local versus remote value thresholds, leaf split/rebalance/join, attr list order, incomplete entry handling during crash recovery, CRC verification, and 64 KiB block-size filesystems. Debug builds should exercise assertions around entry bounds, hash order, free maps, and format conversion.
