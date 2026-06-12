# Research: sources/linux/fs/ext4/migrate.c

## Purpose

`migrate.c` implements ext4 inode block-mapping migration in both directions: from legacy indirect block maps to extents with `ext4_ext_migrate()`, and from a simple extent mapping back to legacy direct blocks with `ext4_ind_migrate()`. These operations rewrite only metadata layout; they preserve the file's data blocks while changing how the inode points to them.

The forward migration builds an extent tree in a temporary inode, swaps that extent tree into the original inode if no racing allocation invalidated the migration, and frees the old indirect metadata blocks. The reverse migration supports only a narrow simple case: one depth-zero extent that fits entirely in the direct block array.

## Important APIs and Data Structures

- `struct migrate_struct`: tracks one contiguous logical-to-physical run while scanning indirect blocks. It stores first/current/last logical blocks and first/last physical blocks.
- `finish_range()`: emits the accumulated contiguous range as one `struct ext4_extent` into the temporary inode.
- `update_extent_range()`: extends the current run when logical and physical blocks remain contiguous; otherwise finishes the old run and starts a new one.
- `update_ind_extent_range()`, `update_dind_extent_range()`, and `update_tind_extent_range()`: recursively scan indirect, double-indirect, and triple-indirect block tables, updating the logical cursor for holes.
- `free_dind_blocks()`, `free_tind_blocks()`, and `free_ind_block()`: free old indirect metadata blocks after a successful swap, with journal credit extension and revoke-credit accounting.
- `ext4_ext_swap_inode_data()`: swaps the temp inode's extent tree into the original inode, sets `EXT4_INODE_EXTENTS`, updates `i_blocks`, clears `EXT4_STATE_EXT_MIGRATE`, frees old indirect metadata, and marks the inode dirty.
- `free_ext_idx()` and `free_ext_block()`: recursively free extent index metadata from the temporary inode on migration failure or failed swap.
- `ext4_ext_migrate(struct inode *inode)`: public indirect-to-extent migration entry point.
- `ext4_ind_migrate(struct inode *inode)`: public extent-to-indirect migration entry point for simple direct-block-compatible files.

## Control Flow

`ext4_ext_migrate()` first rejects filesystems without extents, inodes already using extents, inline-data inodes, and fast symlinks with no blocks. It takes the writepages serialization lock, starts a migration journal transaction, marks fast commit ineligible for the operation, and creates a temporary regular inode near the original inode's group. The temp inode receives the original inode's checksum seed and size, has its link count cleared so eviction will remove it, and is initialized with an empty extent tree.

After the temporary inode is committed, the function sets `EXT4_STATE_EXT_MIGRATE` under `i_data_sem`. This flag is a race detector: block allocation during migration clears it, making the final swap fail with `-EAGAIN`. A new transaction then scans the original inode's `i_data`. Direct blocks are accumulated through `update_extent_range()`. Indirect, double-indirect, and triple-indirect trees are read from disk and recursively scanned, with holes advancing the logical block cursor by the appropriate span. At the end, `finish_range()` inserts the final accumulated extent.

If extent-building failed, `free_ext_block()` releases temporary extent metadata. If it succeeded, `ext4_ext_swap_inode_data()` ensures journal credits, takes the original inode's `i_data_sem` for write, verifies `EXT4_STATE_EXT_MIGRATE`, sets `EXT4_INODE_EXTENTS`, copies the temporary inode's `i_data`, adds the temporary extent metadata blocks to the original inode's `i_blocks`, and frees the old indirect metadata blocks. Cleanup then resets the temporary inode to size zero and an empty extent tree, restores its checksum seed, stops the journal, unlocks/drops it, and releases the writepages lock.

`ext4_ind_migrate()` goes the other direction. It requires extents, rejects bigalloc, forces delayed allocation blocks out with `ext4_alloc_da_blocks()` when delalloc is enabled, takes writepages serialization, starts a migration transaction, and marks fast commit ineligible. Under `i_data_sem`, it checks the extent inode, allows only a depth-zero extent tree with at most one extent, rejects filesystems with physical blocks beyond the indirect format limit, and rejects extents reaching past `EXT4_NDIR_BLOCKS`. It then clears `EXT4_INODE_EXTENTS`, zeroes `i_data`, fills direct block entries from the extent's physical range, and marks the inode dirty.

## Dependencies

The file includes `linux/slab.h`, `ext4_jbd2.h`, and `ext4_extents.h`. It depends on ext4 journaling (`ext4_journal_start()`, `ext4_journal_stop()`, `ext4_journal_ensure_credits()`, `ext4_datasem_ensure_credits()`), extent tree helpers (`ext4_ext_tree_init()`, `ext4_find_extent()`, `ext4_ext_insert_extent()`, `ext4_ext_check_inode()`), block freeing (`ext4_free_blocks()`), block reading (`ext4_sb_bread()`), inode creation and dirtying, checksum seed handling, fast commit ineligibility, quota-related transaction sizing, and writepages serialization.

The migration logic also depends on on-disk indirect block format constants such as `EXT4_NDIR_BLOCKS`, `EXT4_IND_BLOCK`, `EXT4_DIND_BLOCK`, `EXT4_TIND_BLOCK`, and the blocksize-derived count of 32-bit block pointers per indirect block.

## Integration Points

These functions are typically reached from ioctl or administrative paths that request ext4 mapping conversion. They integrate with the allocator through `ext4_free_blocks()` when old metadata is no longer needed, and with extent code when creating or checking extent trees. They explicitly integrate with fast commit by calling `ext4_fc_mark_ineligible()` because mapping-layout rewrites are not represented in fast-commit logs.

The writepages lock integration prevents writeback from racing the metadata rewrite, while `EXT4_STATE_EXT_MIGRATE` detects new block allocation that could make the scanned indirect map stale. The temporary inode is integrated with normal ext4 inode lifecycle: clearing its link count and later `iput()` allow eviction to clean up once migration state has been reset.

## Risks

- The forward migration depends on `EXT4_STATE_EXT_MIGRATE` catching all racing block allocations. A missed clear would allow stale indirect data to replace a newer mapping.
- Journal credit management is incremental and recursive. Underestimating credits while inserting extents or freeing metadata can fail migration midstream and requires correct cleanup of temporary extent blocks.
- Recursive scans must advance `curr_block` exactly over holes. Any off-by-one in indirect, double-indirect, or triple-indirect spans changes logical block numbers in the new extent tree.
- Old indirect metadata is freed only after the swap; failures before that must free only temporary extent metadata, not data blocks or the original mapping.
- `ext4_ind_migrate()` is intentionally narrow. It rejects depth, multiple extents, bigalloc, and direct-block overflow; relaxing those checks would require allocating indirect metadata blocks and much more accounting.
- The local source snapshot shows a duplicated-looking `retval = update_extent_range(handle, tmp_inode,` line in the direct-block loop. If this is not an artifact, it is a build-breaking syntax issue in this file.

## Test and Build Signals

Build signals are strong because migration touches core ext4 headers, extent helpers, journaling, and block-freeing APIs. The duplicated-looking line in the direct block loop should be caught immediately by compiling this file.

Runtime validation signals include successful ioctl-driven migration in both directions, journal replay after interrupted migration, fsck verification of extent and indirect metadata, fast-commit ineligibility coverage, and tests that race mmap/block allocation against `ext4_ext_migrate()` to exercise the `EXT4_STATE_EXT_MIGRATE` failure path. Reverse migration tests should cover empty extent trees, one direct-compatible extent, multiple extents, depth > 0 trees, bigalloc filesystems, and extents that exceed `EXT4_NDIR_BLOCKS`.
