# Research: sources/linux/fs/hfs/catalog.c

## Purpose
Implements HFS catalog B-tree key construction, record construction, lookup by CNID through thread records, creation, deletion, and movement of catalog entries.

## Important APIs/Data Structures
`hfs_cat_build_key()` creates parent/name catalog keys. `hfs_cat_create()`, `hfs_cat_delete()`, and `hfs_cat_move()` are mutation APIs used by VFS directory operations. `hfs_cat_keycmp()` provides Macintosh lexical ordering through `hfs_strcmp()`. `hfs_cat_find_brec()` resolves a CNID to its real catalog entry using thread records. Records are represented by `hfs_cat_rec`, `hfs_cat_dir`, `hfs_cat_file`, and `hfs_cat_thread`.

## Control Flow
Create reserves B-tree space, inserts the CNID thread record first, then inserts the parent/name file or directory record and updates directory size/timestamps. Delete finds the parent/name record, frees resource-fork extents for files, adjusts open directory iterators, removes the catalog record and thread, updates counts, and corrects `next_id`. Move copies the old record to the destination key, removes the old key, then replaces the thread entry unless a legacy file lacks a thread.

## Dependencies
Uses HFS B-tree search and record mutation helpers, filename translation from `trans.c`, string comparison from `string.c`, extent freeing from `extent.c`, inode metadata helpers, and `HFS_SB()` state.

## Integration Points
Called by `dir.c`, `inode.c`, and mount root discovery. It is the central bridge between Linux VFS names and on-disk HFS catalog records.

## Risks
Rename/create rollback is partial: thread insertion may be undone, but later failures can leave metadata requiring fsck. `hfs_correct_next_unused_CNID()` walks leaf nodes backward and is sensitive to corrupt node links and record lengths.

## Test/Build Signals
No direct tests. Exercise with file/dir create, unlink, rename, and mount root lookup on HFS images, then verify catalog consistency with fsck.
