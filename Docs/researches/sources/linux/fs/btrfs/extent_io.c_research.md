# Research: sources/linux/fs/btrfs/extent_io.c

## Purpose

`extent_io.c` implements Btrfs folio, bio, and metadata extent-buffer I/O. It is the main bridge between VFS page-cache operations, Btrfs extent-state locking, file extent maps, ordered extents, compressed I/O, metadata buffer caching, and low-level `btrfs_bio` submission. It covers data read, readahead, writeback, btree metadata writeback/readback, extent-buffer allocation/lifetime, and byte/bitmap access helpers for metadata blocks that may span multiple folios.

## Important APIs and Data Structures

- `struct btrfs_bio_ctrl` is the per-I/O assembly context. It tracks the active `btrfs_bio`, next logical file offset, compression type, ordered-extent boundary, operation flags, read extent generation, completion callback, writeback control, subpage submit bitmap, readahead control, and the last extent-map start used for compressed read merge correctness.
- `extent_buffer_cache` is the slab cache for `struct extent_buffer`.
- Exported/init APIs include `extent_buffer_init_cachep()`, `extent_buffer_free_cachep()`, `btrfs_read_folio()`, `btrfs_writepages()`, `btree_writepages()`, `btrfs_readahead()`, `extent_write_locked_range()`, `extent_invalidate_folio()`, `try_release_extent_mapping()`, `try_release_extent_buffer()`, `alloc_extent_buffer()`, `alloc_dummy_extent_buffer()`, `btrfs_clone_extent_buffer()`, `find_extent_buffer()`, `free_extent_buffer()`, `free_extent_buffer_stale()`, `read_extent_buffer_pages()`, `read_extent_buffer_pages_nowait()`, and extent-buffer memory/bitmap helpers.
- Metadata-buffer state is represented by `EXTENT_BUFFER_*` bits: uptodate, dirty, tree ref, stale, writeback, unmapped, write error, zoned zeroout, and reading.
- `struct btrfs_eb_write_context` carries metadata writeback context, including zoned block-group state.
- `struct eb_batch` batches extent-buffer references found in the metadata buffer xarray for writeback and wait loops.

## Control Flow

Data reads start in `btrfs_read_folio()` or `btrfs_readahead()`. Both lock the inode `io_tree` range through `lock_extents_for_read()`, which waits for ordered extents unless they can be safely skipped because the locked folios are dirty or already uptodate. `btrfs_do_readpage()` then ensures folio private state exists, zeroes beyond `i_size`, looks up or caches extent maps with `get_extent_map()`, handles holes and inline extents locally, and submits regular or compressed reads through `submit_extent_folio()`. `end_bbio_data_read()` verifies fsverity when needed, zeroes straddling `i_size`, marks subpage or whole folio uptodate, and unlocks read ranges.

Data writeback starts in `btrfs_writepages()`, which serializes zoned relocation writes and calls `extent_write_cache_pages()`. That function walks dirty folios using writeback tags, waits for conflicting writeback for sync/subpage cases, clears dirty-for-IO, and calls `extent_writepage()`. `extent_writepage()` handles truncation, verifies folio private state, runs `writepage_delalloc()` to lock and convert delalloc ranges into ordered extents, then calls `extent_writepage_io()` to submit individual sectors. `submit_one_sector()` resolves each sector with `btrfs_get_extent()`, clears dirty/sets writeback, and appends to `btrfs_bio_ctrl`; `submit_write_bio()` flushes or fails the assembled bio. `end_bbio_data_write()` clears ordered/writeback bits, propagates mapping errors, and completes the ordered extent.

Metadata writeback is separate. `btree_writepages()` scans the filesystem `buffer_tree` xarray for dirty or to-write extent buffers, handles zoned metadata write-pointer constraints, locks each buffer through `lock_extent_buffer_for_io()`, and submits it through `write_one_eb()`. `prepare_eb_write()` zeroes unused btree node/leaf regions before writeout. `end_bbio_meta_write()` records btree write errors, clears metadata folio writeback, clears xarray writeback marks, and wakes waiters.

Extent-buffer allocation flows through `alloc_extent_buffer()`: validate alignment, check for an existing xarray entry, allocate an `extent_buffer`, preallocate subpage state when needed, allocate folios, attach them to the btree inode filemap, set contiguous direct address if possible, and insert into `fs_info->buffer_tree` with `__xa_cmpxchg()`. Failure paths detach folios before unlocking/putting them. `find_extent_buffer()` and `free_extent_buffer()` maintain refcounts, stale/tree references, RCU freeing, and xarray removal. Dummy and cloned buffers are marked unmapped and use private folios outside the normal xarray lifetime.

Extent-buffer reads use `read_extent_buffer_pages_nowait()` to avoid duplicate reads via `EXTENT_BUFFER_READING`, submit a metadata read bio, validate the parent check in `end_bbio_meta_read()`, then mark the buffer uptodate or failed. Synchronous `read_extent_buffer_pages()` waits for the reading bit to clear.

The byte access helpers (`read_extent_buffer()`, `write_extent_buffer()`, `copy_extent_buffer()`, `memcpy_extent_buffer()`, `memmove_extent_buffer()`, `memzero_extent_buffer()`, `extent_buffer_bitmap_set()`, `extent_buffer_bitmap_clear()`) route through `eb->addr` for contiguous buffers or compute folio index/offset for split buffers. Range checks protect against metadata access outside `eb->len`.

## Dependencies

This file depends on Linux MM and block I/O primitives (`folio`, page cache, writeback, `bio`, xarray, RCU, fsverity), Btrfs extent state (`extent-io-tree.h`), file extent maps (`extent_map.h`), ordered extents and delalloc (`file.h`, `file-item.h`, `btrfs_inode.h`), compressed I/O (`compression.h`), Btrfs bio submission (`bio.h`), metadata validation and accessors (`disk-io.h`, `accessors.h`), subpage support (`subpage.h`), zoned mode (`zoned.h`, `block-group.h`), transactions, and filesystem state/counters.

## Integration Points

- VFS address-space operations call `btrfs_read_folio()`, `btrfs_readahead()`, `btrfs_writepages()`, `btree_writepages()`, release, and invalidate helpers.
- Btrfs file writeback and ordered extent code rely on `extent_write_locked_range()` and the delalloc/writeback cleanup paths.
- Btree code allocates, finds, reads, clones, dirties, clears, and releases `extent_buffer` instances through this file.
- Zoned mode hooks (`btrfs_check_meta_write_pointer()`, zoned data relocation lock, zone finish scheduling) are embedded in data and metadata writeback.
- Metadata tree accessors and tree-checking assume the extent-buffer memory helpers correctly handle subpage, multi-page, and contiguous-buffer layouts.

## Risks

- Refcount, `EXTENT_BUFFER_TREE_REF`, stale, xarray, and RCU interactions are subtle; mistakes can produce use-after-free, leaks, or dirty buffers freed while still reachable.
- Subpage handling uses private bitmap state for both data and metadata; clearing the wrong private state can corrupt adjacent sectors or buffers sharing a folio.
- Writeback ordering around ordered extents, delalloc conversion, and compression has multiple asynchronous unlock paths. Error cleanup must mark ordered ranges finished exactly once.
- Compressed read merging is intentionally restricted by `last_em_start`; relaxing it can return zeroed or mismapped data for ranges pointing to the same compressed extent with different offsets.
- Metadata write errors must set filesystem error bits per tree/log index; missing that can let transactions commit invalid tree blocks.
- Zoned metadata writeback depends on write-pointer serialization and zeroout semantics; generic dirty clearing cannot be applied blindly.

## Test and Build Signals

- Build coverage requires `fs/btrfs/extent_io.o` and its declarations in `extent_io.h` to compile across normal, debug, subpage, zoned, fsverity, and sanity-test configurations.
- Runtime signals include generic Btrfs buffered read/write/readahead tests, fsync and ordered-extent stress, compressed file reads/writes, subpage-sector tests, metadata writeback tests, zoned-mode tests, and memory pressure/release-folio paths.
- Debug builds add assertions, extent-buffer leak reporting, and metadata access checks that should catch many lifetime and range violations.
- Sanity-test builds expose `find_lock_delalloc_range()` and `alloc_test_extent_buffer()` paths.
