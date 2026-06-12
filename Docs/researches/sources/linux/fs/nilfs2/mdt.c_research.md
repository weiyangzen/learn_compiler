# Research: sources/linux/fs/nilfs2/mdt.c

## Purpose
`mdt.c` provides generic metadata-file support for NILFS. It reads, creates, deletes, forgets, writes back, initializes, and snapshots metadata-file blocks used by cpfile, DAT, ifile, sufile, and other metadata inodes.

## Important APIs/data structures
- `nilfs_mdt_get_block()`, `nilfs_mdt_find_block()`, `nilfs_mdt_delete_block()`, and `nilfs_mdt_forget_block()` are the core block access/manipulation APIs.
- `nilfs_mdt_fetch_dirty()`, `nilfs_mdt_mark_dirty()` callers, and `def_mdt_aops` integrate with writeback and segment construction.
- `nilfs_mdt_init()`, `nilfs_mdt_clear()`, `nilfs_mdt_destroy()`, and `nilfs_mdt_set_entry_size()` manage metadata inode private state.
- Shadow-map APIs include `nilfs_mdt_setup_shadow_map()`, `nilfs_mdt_save_to_shadow_map()`, `nilfs_mdt_freeze_buffer()`, `nilfs_mdt_get_frozen_buffer()`, `nilfs_mdt_restore_from_shadow_map()`, and `nilfs_mdt_clear_shadow_map()`.

## Control flow
Reads grab page-cache buffers by metadata block offset, look up physical blocks through the inode bmap, submit reads, and optionally readahead following blocks. Creation starts a NILFS transaction, grabs a buffer, inserts the block into the metadata bmap, zeroes and optionally initializes the block, marks it uptodate/dirty, and commits. Deletion removes the bmap entry and forgets the page-cache buffer. Writeback redirties metadata folios and triggers segment construction for synchronous writeback. Shadow maps copy dirty data and associated btnode cache pages into a paired shadow inode, freeze redirected buffers, and can later restore or clear them.

## Dependencies
The file depends on bmap operations, transactions and segment construction, btnode caches for metadata B-trees, NILFS page helpers, persistent allocation cache teardown, tracepoints, and Linux writeback/mm/buffer-head primitives.

## Integration points
`cpfile.c`, `dat.c`, and `ifile.c` build their metadata files on these APIs. DAT uses shadow maps to protect committed translations during GC. Inode cleanup calls metadata clear/destroy hooks.

## Risks
Metadata block creation and shadow restore must keep bmap state, dirty folios, and btnode caches synchronized. The checked source text contains a duplicated commented assignment in the `-EEXIST` retry block of `nilfs_mdt_get_block()`, suggesting nearby retry logic deserves review. Writeback intentionally does not directly write metadata pages; it asks the segment constructor to log them.

## Test/build signals
Runtime coverage should include metadata block create/read/delete, readahead over sparse metadata files, cpfile/DAT/ifile initialization, dirty metadata writeback under sync, read-only remount discarding dirty folios, and shadow-map save/restore during GC abort.
