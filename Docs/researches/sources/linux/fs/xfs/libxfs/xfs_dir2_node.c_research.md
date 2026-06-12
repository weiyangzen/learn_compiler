# Research: sources/linux/fs/xfs/libxfs/xfs_dir2_node.c

## Purpose

`xfs_dir2_node.c` implements node-format directory support for large XFS directories. Node format uses the generic directory/attribute btree path to index multiple leafn blocks, keeps names in data blocks, and stores per-data-block free-space summaries in separate free blocks.

The file handles conversion from leaf to node, leafn split/join logic, free-block allocation and trimming, and top-level add, lookup, remove, and replace operations for node-format directories.

## Important APIs And Data Structures

- `xfs_dir2_db_to_fdb` and `xfs_dir2_db_to_fdindex` map a data block number to its free-space block and slot.
- `xfs_dir3_free_buf_ops`, `xfs_dir2_free_read`, and `xfs_dir2_free_try_read` verify and read directory free-space blocks.
- `xfs_dir2_free_hdr_from_disk` and the local `xfs_dir2_free_hdr_to_disk` abstract v2/v3 free headers through `struct xfs_dir3_icfree_hdr`.
- `xfs_dir2_leaf_to_node` converts a leaf1 directory to leafn plus a separate free block.
- `xfs_dir2_leafn_lookup_int` routes lookup behavior to add-name or entry-search variants.
- `xfs_dir2_leafn_split`, `xfs_dir2_leafn_toosmall`, and `xfs_dir2_leafn_unbalance` implement leafn btree split and join support.
- `xfs_dir2_node_addname`, `xfs_dir2_node_lookup`, `xfs_dir2_node_removename`, and `xfs_dir2_node_replace` are the top-level node-format operations.
- `xfs_dir2_node_trim_free` removes trailing empty free-space blocks.

The key structures are `xfs_dir2_leaf` leafn blocks, `xfs_dir2_free` / `xfs_dir3_free` free blocks, `xfs_da_state` btree cursors, `xfs_da_state_blk` path entries, and data-block records managed by `xfs_dir2_data.c`.

## Control Flow

Free-space block reads start with `__xfs_dir3_free_read`, which delegates to `xfs_da_read_buf`, verifies magic, checksum, uuid, block address, owner, `firstdb`, `nvalid`, and `nused`, and assigns the directory free buffer log type.

`xfs_dir2_leaf_to_node` grows the directory in free-space range, initializes a new free block, copies the leaf1 tail `bests` table into the free block, counts active free entries, logs the free block, changes the leaf magic from leaf1 to leafn, changes buffer ops/log type, and logs the leaf header.

Add-name lookup first uses `xfs_da3_node_lookup_int` to locate the leaf and insertion point. The add-name lookup variant tries to find a same-hash data block with enough free space by consulting corresponding free blocks, then `xfs_dir2_node_addname_int` either reuses that block, scans free blocks backwards for a slot, or allocates a new data block and possibly a new free block. It consumes data free space, writes the data entry, updates the free table, records the data block and offset in `args`, and then `xfs_dir2_leafn_add` inserts the leaf entry or triggers `xfs_da3_split`.

Lookup and replace use the non-add lookup variant, which walks matching leaf hashes, reads data blocks as needed, supports case-insensitive matches, and stores the matching data buffer in `state->extrablk`.

Removal uses `xfs_dir2_leafn_remove` to mark the leaf entry stale, free the data entry, update the data block bestfree table, update the free-space block if the largest free region changed, optionally punch out an empty data block, and signal whether the leaf is sparse enough for btree joining. The top-level remove fixes btree hashes, joins small leaves when possible, and attempts node-to-leaf conversion.

## Dependencies

The file depends on leaf helpers from `xfs_dir2_leaf.c`, data-block helpers from `xfs_dir2_data.c`, directory btree routines such as `xfs_da3_node_lookup_int`, `xfs_da3_split`, `xfs_da3_join`, and `xfs_da3_path_shift`, bmap extent queries, transaction buffer logging, and XFS health/corruption reporting.

## Integration Points

Node format is the scalable endpoint for directory growth. Leaf code calls `xfs_dir2_leaf_to_node` when leaf1 cannot hold more hash/free-space metadata, and remove paths call `xfs_dir2_node_to_leaf` from the leaf file when shrinkage permits. Free-space block management integrates tightly with data-block bestfree changes: every data block's `bf[0]` must match exactly one free-block `bests` entry unless the data block is absent.

## Risks

The mapping between data block numbers, free block numbers, and free entry indexes is central and easy to corrupt if geometry assumptions change. Buffer ownership is complex because `state->extrablk` can hold either a free block or a data block depending on operation mode. Split/rebalance and join logic must preserve hash ordering and stale counts. No-space-reservation paths deliberately leave some empty blocks behind, so cleanup routines must tolerate holes and delayed trimming.

## Test And Build Signals

Build signals include correct cross-file prototypes for leafn split/join callbacks and free-block read helpers. Runtime signals should include large-directory add/remove/lookup workloads that force leaf splits, btree joins, free block allocation, holes in free-block ranges, data-block punching, and node-to-leaf shrink. Corruption tests should target free header bounds, wrong `firstdb`, `nused > nvalid`, stale leaf counts, bad data/free block mapping, and inconsistent data-block `bf[0]` versus free-block `bests`.
