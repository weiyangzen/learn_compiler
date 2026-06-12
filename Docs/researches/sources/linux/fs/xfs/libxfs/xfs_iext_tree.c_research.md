# Research: sources/linux/fs/xfs/libxfs/xfs_iext_tree.c

## Purpose
Implements the in-core extent tree used by XFS inode forks. It packs `struct xfs_bmbt_irec` state into compact records, stores those records in a small B+tree-like structure, and provides cursor-based insert, remove, update, lookup, and iteration helpers.

## Important APIs and Data Structures
The central data structures are `struct xfs_iext_rec`, `struct xfs_iext_node`, `struct xfs_iext_leaf`, and `struct xfs_iext_cursor`. Public entry points include `xfs_iext_count`, `xfs_iext_first`, `xfs_iext_last`, `xfs_iext_next`, `xfs_iext_prev`, `xfs_iext_insert_raw`, `xfs_iext_insert`, `xfs_iext_remove`, `xfs_iext_lookup_extent`, `xfs_iext_lookup_extent_before`, `xfs_iext_update_extent`, `xfs_iext_get_extent`, and `xfs_iext_destroy`.

## Control Flow
Extent records are encoded by `xfs_iext_set` and decoded by `xfs_iext_get`. Lookup descends internal nodes with offset keys to the target leaf, then scans leaf records. Insert allocates or grows the root, shifts records into place, splits full leaves or nodes, and propagates new separator keys upward. Remove clears and shifts records, updates parent keys when the first key changes, merges underfull leaves or nodes when possible, and collapses a root with a single child. Tree mutations increment the fork sequence counter before changing the tree.

## Dependencies
The file depends on XFS mount, inode, trace, bit-mask, and bmbt record definitions. It uses kernel allocation primitives with no-fail flags, assertion macros, XFS stats, and `xfs_iext_state_to_fork` from inode fork code.

## Integration Points
`xfs_inode_fork.c` uses this file to build in-core extent arrays from on-disk extents and to serialize extents back during inode flush. Mapping, bmap, writeback, reflink, and COW code use the cursor API to find and mutate fork mappings. The `if_seq` update is an integration point with COW/writeback fast paths that can skip work when the fork has not changed.

## Risks
The packed bit layout must stay consistent with bmbt field widths; an incorrect shift or mask corrupts file offsets, block numbers, or unwritten state. Split, merge, and key-update paths are sensitive to off-by-one errors because internal keys mirror the first record in each child. The recursive destroy path is intentionally stack-conscious. Callers must hold the appropriate inode locking and pass valid cursors.

## Test and Build Signals
Build coverage comes from XFS libxfs compilation and consumers of `xfs_inode_fork.h`. Runtime signals include correct extent iteration after inode load, successful bmap lookups across leaf boundaries, stress of extent insertion/removal with split and merge behavior, and tracepoints for insert, remove, and update paths.
