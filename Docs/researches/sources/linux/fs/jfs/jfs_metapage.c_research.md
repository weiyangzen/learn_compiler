# Research: sources/linux/fs/jfs/jfs_metapage.c

## Purpose

`jfs_metapage.c` implements JFS metadata-page caching on top of Linux folios. A metapage represents a filesystem metadata block-sized view inside a page cache folio, with JFS-specific locking, dirty/sync/discard flags, logsync participation, and direct metadata I/O. It bridges allocation/inode/tree/map code, the transaction manager, and journal sync-point advancement.

## Important APIs/Data Structures

- Public lifecycle APIs: `metapage_init()` and `metapage_exit()` create/destroy the `jfs_mp` slab cache and mempool.
- Public access APIs: `__get_metapage()`, `read_metapage()`, `get_metapage()`, `grab_metapage()`, `release_metapage()`, `hold_metapage()`, `put_metapage()`, `force_metapage()`, and `__invalidate_metapages()`.
- `jfs_metapage_aops` provides address-space operations: `.read_folio`, `.writepages`, `.release_folio`, `.invalidate_folio`, `.dirty_folio`, and optional `.migrate_folio`.
- `struct meta_anchor` is used when multiple `PSIZE` metapages fit in one kernel page; it tracks metapage slots and aggregate I/O completion state.
- Internal helpers include `folio_to_mp()`, `insert_metapage()`, `remove_metapage()`, `metapage_get_blocks()`, `metapage_read_folio()`, `metapage_write_folio()`, `remove_from_logsync()`, and migration helpers.

## Control Flow

`__get_metapage()` maps a logical metadata block to a page index and offset, selects either the direct inode mapping for absolute block access or the inode mapping for regular metadata files, reads or grabs the folio, and finds or allocates a `struct metapage`. Existing metapages are reference-counted and locked; new ones are initialized with `COMMIT_PAGE`, `logical_size`, `data`, `index`, and a folio-private slot.

Writers mark metapages dirty via header helpers. `release_metapage()` unlocks the metapage, decrements its reference, marks the folio dirty if needed, performs synchronous writeout for `META_sync`, removes clean logged pages from `log->synclist`, and opportunistically drops unused metapages.

`metapage_writepages()` iterates dirty folios and calls `metapage_write_folio()`. That function scans each `PSIZE` slot, skips clean metapages, redirties `nohomeok` pages unless force-write is set, translates metadata logical blocks through `xtLookup()`, coalesces contiguous disk blocks into bios, sets `META_io`, and submits write bios. Completion clears `META_io`, removes pages from logsync when `mp->lsn` is set, records mapping errors, and ends folio writeback.

`metapage_read_folio()` maps readable blocks and submits read bios for the folio. Completion aggregates status through `inc_io()`/`dec_io()` and calls `folio_end_read()`. Release and invalidate paths refuse to drop referenced, nohomeok, or dirty metapages and remove clean logged metapages from logsync before freeing them.

`__invalidate_metapages()` marks direct-mapping metapages in an extent as discarded, clears dirty state, and removes any logsync state so freed metadata is not written later.

## Dependencies

The file uses Linux folio/page-cache, bio, mempool/slab, writeback, migration, and buffer-head interfaces. Internal JFS dependencies include `jfs_incore.h` for `JFS_SBI`, `jfs_superblock.h`, `jfs_filsys.h` for `PSIZE`/block constants, `jfs_txnmgr.h` for `COMMIT_PAGE`, `metapage_nohomeok()` semantics, and `jfs_logmgr.h` through transaction/logsync structures.

## Integration Points

- Metadata consumers call `read_metapage()` or `get_metapage()` to access B+tree, inode map, block map, and special inode pages.
- `txLock()` marks metapages `nohomeok` so home writeback does not reach disk before the corresponding log records are durable.
- `lmLog()` inserts metapages into `log->synclist` through their common logsync prefix; writeback completion calls `remove_from_logsync()` to let sync points advance.
- `jfs_umount()` and `jfs_umount_rw()` flush direct inode mappings, which invokes these address-space operations.
- Extent-free paths use `invalidate_pxd_metapages()`, `invalidate_dxd_metapages()`, and `invalidate_xad_metapages()` wrappers from the header.

## Risks

- Metapage locking deliberately drops and reacquires the folio lock while sleeping; changes can introduce races or deadlocks with release/invalidate/writeback paths.
- `nohomeok` is a journaling correctness barrier. Writing a metapage home too early can expose metadata updates before commit recovery can replay them.
- Multi-metapage folio support depends on correct folio-private anchor indexing and aggregate I/O counters; mistakes can leak kmap references or end writeback too early.
- `metapage_get_blocks()` returns zero for unmapped or out-of-range metadata; writeback treats that as an error path with deferred `dec_io()` accounting.
- Migration must not move locked metapages and must update `mp->data` and `mp->folio` consistently.

## Test/Build Signals

- Build coverage requires current folio, bio, mempool, and optional `CONFIG_MIGRATION` APIs.
- Runtime tests should cover metadata read/write, synchronous `flush_metapage()`, discard/invalidate of freed extents, and forced writeback.
- Journal stress should confirm `log->synclist` drains after metadata writeback and that dirty `nohomeok` metapages are redirtied until commit permits home writes.
- Fault injection for bio read/write errors should surface mapping errors and avoid stuck writeback.
