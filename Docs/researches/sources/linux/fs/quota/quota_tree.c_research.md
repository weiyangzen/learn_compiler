# Research: sources/linux/fs/quota/quota_tree.c

## Purpose
`quota_tree.c` implements the on-disk trie used by VFS quota format v2. It manages tree blocks, data blocks containing quota entries, free-block lists, free-entry lists, dquot insertion, lookup, deletion, read/write, release cleanup, and next-id traversal.

## Important APIs/data structures
Exported APIs are `qtree_entry_unused`, `qtree_write_dquot`, `qtree_delete_dquot`, `qtree_read_dquot`, `qtree_release_dquot`, and `qtree_get_next_id`. The core state is `struct qtree_mem_dqinfo`, format-specific `struct qtree_fmt_operations`, and the disk data-block header `struct qt_disk_dqdbheader`. `QT_TREEOFF` marks the root tree block.

## Control flow
`qtree_read_dquot` finds an entry offset by walking tree blocks from `QT_TREEOFF`; absent records become fake zero dquots. `qtree_write_dquot` inserts the dquot if it has no offset, converts memory state through `mem2disk_dqblk`, and writes the entry. Insertion recursively allocates missing tree blocks, then finds or creates a data block with a free entry. Deletion removes the data entry, updates free-entry/free-block lists, and prunes empty tree blocks except the root. `qtree_release_dquot` deletes fake zero-usage dquots. `qtree_get_next_id` recursively searches for the next populated path at or after the current id.

## Dependencies
The file depends on superblock `quota_read` and `quota_write`, endian conversion helpers, quota stats, `mark_info_dirty`, `quota_error`, memory allocation, and `struct qtree_mem_dqinfo` fields prepared by `quota_v2.c`.

## Integration points
`quota_v2.c` wraps these functions under `dqio_sem` and supplies the v2r0/v2r1 disk conversion callbacks. `dquot.c` reaches this code through quota format callbacks when acquiring, committing, releasing, or enumerating dquots.

## Risks
Tree corruption risks are high: invalid block numbers, cycles, inconsistent free lists, and mismatched `dq_off` values are detected with `quota_error` and `-EIO`/`-EUCLEAN`, but recovery is limited. Allocation and insertion must update file-info dirty state whenever block counters or free-list heads change. The fixed `MAX_QTREE_DEPTH` limits recursion and must stay compatible with `qtree_depth`.

## Test/build signals
Build coverage comes from the v2 quota format module. Runtime signals include creating sparse high-id quota records, deleting records to exercise free lists, `Q_GETNEXTQUOTA` enumeration, corrupted quota-file rejection, and quota writeback tests that allocate new tree/data blocks.
