# Research: sources/linux/fs/ext4/inode.c

## Purpose

`inode.c` is the central ext4 inode implementation. It covers inode lifetime, block mapping, buffered writes, delayed allocation, writeback, direct-I/O/DAX iomap mapping, truncation and hole punching, raw inode load/store, inode flags, timestamps, journaling mode changes, page-fault write preparation, and VFS attribute/stat integration.

The file bridges VFS/page-cache operations to ext4-specific allocation, extent/indirect mapping, journaling, orphan recovery, extent status cache, xattrs/inline data, quota accounting, fscrypt, fsverity, fast commit, and DAX.

## Important APIs and Data Structures

- Inode checksum helpers: `ext4_inode_csum()`, `ext4_inode_csum_verify()`, and `ext4_inode_csum_set()` protect raw inode metadata when metadata checksums are enabled.
- Lifetime APIs: `ext4_inode_is_fast_symlink()` identifies inline symlink storage in `i_data`; `ext4_evict_inode()` performs final cleanup, truncation, xattr deletion, orphan removal, and inode freeing.
- Mapping APIs: `ext4_map_blocks()`, `ext4_map_query_blocks()`, `ext4_map_create_blocks()`, `_ext4_get_block()`, `ext4_get_block()`, `ext4_get_block_unwritten()`, `ext4_getblk()`, and `ext4_bread()` map logical blocks to physical blocks and update the extent status cache.
- Delayed allocation state: `ext4_da_reserve_space()`, `ext4_da_release_space()`, `ext4_da_update_reserve_space()`, `ext4_insert_delayed_blocks()`, `ext4_da_map_blocks()`, and `struct mpage_da_data` track reserved clusters and delayed extents before writeback.
- Buffered write APIs: `ext4_write_begin()`, `ext4_write_end()`, `ext4_journalled_write_end()`, `ext4_da_write_begin()`, `ext4_da_write_end()`, and `ext4_block_write_begin()` prepare folios and journal/block mappings.
- Writeback APIs: `mpage_prepare_extent_to_map()`, `mpage_map_and_submit_buffers()`, `mpage_map_one_extent()`, `mpage_map_and_submit_extent()`, `ext4_do_writepages()`, `ext4_writepages()`, `ext4_normal_submit_inode_data_buffers()`, and `ext4_dax_writepages()`.
- Address-space operation tables: `ext4_aops`, `ext4_journalled_aops`, `ext4_da_aops`, and `ext4_dax_aops`, selected by `ext4_set_aops()`.
- Iomap APIs: `ext4_iomap_begin()`, `ext4_iomap_begin_report()`, `ext4_iomap_alloc()`, `ext4_set_iomap()`, `ext4_iomap_ops`, and `ext4_iomap_report_ops`.
- Truncation and hole APIs: `ext4_block_zero_eof()`, `ext4_zero_partial_blocks()`, `ext4_update_disksize_before_punch()`, `ext4_punch_hole()`, `ext4_truncate()`, and `ext4_setattr()`.
- Raw inode APIs: `ext4_fill_raw_inode()`, `__ext4_get_inode_loc()`, `ext4_get_inode_loc()`, `__ext4_iget()`, `ext4_do_update_inode()`, `ext4_mark_iloc_dirty()`, `ext4_reserve_inode_write()`, and `__ext4_mark_inode_dirty()`.
- Journal mode and page fault APIs: `ext4_change_inode_journal_flag()`, `ext4_page_mkwrite()`, and `ext4_block_page_mkwrite()`.

## Control Flow

Inode load flows through `__ext4_iget()`. It validates inode number and iget flags, reads the inode-table block with `__ext4_get_inode_loc_noinmem()`, verifies checksum, decodes mode/uid/gid/project id/link count/flags/size/block count/timestamps/version, checks illegal flag combinations such as inline-data plus extents, validates xattr and block references, initializes inline-data state through `ext4_iget_extra_inode()`, assigns VFS operation tables by file type, selects address-space operations for regular files, and unlocks the new inode. Failures call `iget_failed()`.

Block mapping begins with `ext4_map_blocks()`. It bounds the request, checks mapping lock expectations, probes the extent status tree, optionally returns cached results, queries extents or indirect blocks under `i_data_sem`, validates mapped physical blocks, and if creation is requested, takes `i_data_sem` for write and calls `ext4_map_create_blocks()`. Newly allocated written blocks may be added to ordered-data tracking, and the fast-commit range is recorded.

Buffered non-delalloc writes call `ext4_write_begin()`. Inline data is attempted first. Otherwise the code gets a folio before starting a journal handle, prepares buffers with `ext4_block_write_begin()` using either normal or unwritten mapping, grabs journal write access for data-journal mode, and returns the locked folio. `ext4_write_end()` commits copied bytes, updates `i_size`, marks the inode dirty when size changed, stops the journal, and truncates failed post-EOF allocations through orphan cleanup.

Delayed allocation writes call `ext4_da_write_begin()`. If free space is tight or verity is active, it falls back to non-delalloc. Otherwise it tries inline data, prepares delayed buffers with `ext4_da_get_block_prep`, and defers physical allocation. `ext4_da_write_end()` updates page cache and may update `i_disksize` immediately only when the write lands in already mapped blocks; otherwise writeback advances disk size after allocation.

Writeback is coordinated by `ext4_writepages()` and `ext4_do_writepages()`. The code handles emergency read-only state, inline-data destruction before block writeback, data=journal commit/checkpoint behavior, cyclic writeback ranges, bio plugging, folio scanning, extent accumulation, journal credit reservation, block allocation, buffer submission, unwritten extent conversion via io_end, ENOSPC retry after journal commit, and writeback index updates. `struct mpage_da_data` carries current position, target mapping, IO submission state, and whether metadata mapping is allowed.

Truncate and hole punching prioritize crash consistency. `ext4_setattr()` handles size changes under `i_rwsem`: it may convert oversized inline data, order old data before shrink, wait for DIO, break DAX layouts, zero EOF tails for extension, journal `i_size`/`i_disksize` updates under `i_data_sem`, truncate page cache, and call `ext4_truncate()`. `ext4_truncate()` handles inline truncation first, zeroes partial EOF blocks, adds the inode to the orphan list, removes extents or indirect blocks under `i_data_sem`, marks the inode dirty, and removes the orphan entry for linked files. `ext4_punch_hole()` updates `i_disksize`, drops page cache, zeroes partial edge blocks, removes whole-block ranges from extent/indirect trees, and inserts hole status entries.

Raw inode writeback is driven by `__ext4_mark_inode_dirty()`. It reserves inode write access, optionally expands `i_extra_isize`, then calls `ext4_mark_iloc_dirty()`, which tracks fast-commit inode state and delegates to `ext4_do_update_inode()`. That routine serializes raw inode fields, handles large-file feature enabling, updates lazytime siblings in the same inode table block, dirties metadata through JBD2, clears `EXT4_STATE_NEW`, and updates fsync transaction tracking.

Iomap mapping is used for direct I/O, DAX, fiemap, bmap, and swap activation. `ext4_iomap_begin()` maps or allocates ranges, uses unwritten extents for overwrite/direct I/O when appropriate, supports DAX zeroing allocation, and has an atomic-write path that ensures contiguous single-extent mappings. `ext4_iomap_begin_report()` also reports inline data via `ext4_inline_data_iomap()`.

`ext4_page_mkwrite()` handles mmap write faults. It starts page-fault protection, updates file time, converts inline data, chooses delalloc or journal/block allocation behavior, ensures blocks are mapped for the faulting folio, journals data if needed, and returns the correct VM fault code.

## Dependencies

This file depends on Linux VFS, folio/page-cache, buffer-head, writeback, iomap, DAX, quota, fscrypt, fsverity, block-device, and VM fault APIs. Ext4-local dependencies include journaling wrappers from `ext4_jbd2.h`, xattr support, ACL/truncate helpers, extent and indirect block mappers, extent status cache, multi-block allocator, fast commit, orphan handling, directory/file operation tables, and tracepoints.

Synchronization depends on `i_rwsem`, `i_data_sem`, `invalidate_lock`, folio locks, buffer locks, journal transaction locking, inode spinlocks, raw inode locks, and writepages allocation semaphores. Correct journal credit accounting is supplied by `ext4_meta_trans_blocks()`, `ext4_chunk_trans_extent()`, and `ext4_chunk_trans_blocks()`.

## Integration Points

- VFS inode lifecycle integrates through `__ext4_iget()`, `ext4_evict_inode()`, `ext4_write_inode()`, `ext4_setattr()`, `ext4_getattr()`, and `ext4_file_getattr()`.
- Page-cache integration is through address-space operations selected by `ext4_set_aops()`.
- Inline data integration is pervasive: load detects inline xattrs, writes try inline first, writeback destroys inline state before normal block IO, truncate delegates to inline truncation, iomap report exposes inline extents, and mmap faults force conversion.
- Journaling and fast commit integration occurs on inode dirties, block allocation, range tracking, orphan operations, data=journal handling, and journal mode switching.
- Extent and indirect mapping code are both supported; mapping paths branch on `EXT4_INODE_EXTENTS`.
- DAX/direct-I/O integration uses iomap and rejects unsupported states such as inline data, data journaling, encryption, and verity for DAX enablement.
- Quota integration reserves/releases delayed allocation space and handles uid/gid/project changes in `ext4_setattr()`.

## Risks

- Crash consistency depends on precise ordering between data writeout, metadata journaling, orphan-list updates, `i_size`, and `i_disksize`. Reordering in truncate/write-end paths can expose stale blocks or lose size updates.
- The extent status cache is a performance and correctness accelerator; stale delayed, hole, written, or unwritten entries can cause wrong allocations or incorrect reads.
- Lock ordering is complex across journal handles, folio locks, `i_data_sem`, `invalidate_lock`, and writepages semaphores. Several paths intentionally acquire folios before transactions or defer journal stop until IO submission is safe.
- Inline-data conversion is a boundary between two storage formats. Callers must handle `EXT4_STATE_MAY_INLINE_DATA`, folio state, and page-fault/writeback conversion races.
- ENOSPC and journal-credit exhaustion paths frequently retry; missing cleanup can leak reservations, leave orphan entries, or leave dirty folios locked.
- Atomic write and bigalloc paths assume contiguous mapping guarantees; slow-path failures intentionally return corruption-style errors if invariants break.
- Raw inode decoding must reject invalid extra inode size, checksums, xattr blocks, mode/flag combinations, sizes, and symlink contents to avoid mounting corrupted metadata as valid VFS state.
- Data=journal mode has special dirty-folio and invalidation rules; pinned folios and commit interactions are subtle.

## Test and Build Signals

- Build coverage requires the ext4 filesystem objects and configuration combinations for extents, indirect mappings, journaling, delayed allocation, DAX, quota, encryption, verity, bigalloc, metadata checksums, and KUnit static stubs.
- Unit-level signal in this subset comes from `inode-test.c`, which validates timestamp decode behavior used by inode load macros.
- Runtime filesystem tests should cover buffered writes, delayed allocation, direct I/O, DAX writeback, mmap writes, truncate up/down, hole punching, fast symlinks, inline data conversion, data=ordered/writeback/journal modes, bigalloc, ENOSPC retry, fscrypt direct-I/O alignment, and crash recovery with orphan cleanup.
- Useful failure signals include metadata checksum errors, `-EFSCORRUPTED`, `-EFSBADCRC`, `-ENOSPC`, `-EIO`, warnings from extent status length assertions, invalid block mapping reports, and orphan-list cleanup warnings.
- fsck after fault injection or crash replay is an important integration signal because many paths are designed around restartable truncation and journal replay consistency.
