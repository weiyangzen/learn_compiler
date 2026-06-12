# Research: sources/linux/fs/buffer.c

## Purpose
`buffer.c` implements the Linux buffer-head compatibility layer used by block-backed filesystems and block device mappings. It manages `struct buffer_head` allocation, lookup, dirty tracking, read/write submission, page-cache folio buffer attachment, writeback, invalidation, fsync support for metadata buffers, and synchronous/asynchronous completion handling. The file is central for older or buffer-head based filesystems that still map logical file blocks through `get_block_t` callbacks rather than newer iomap-only paths.

## Important APIs and Data Structures
The main data structure is `struct buffer_head`, with state bits such as `BH_Lock`, `BH_Dirty`, `BH_Uptodate`, `BH_Mapped`, `BH_Async_Read`, `BH_Async_Write`, `BH_Delay`, `BH_Unwritten`, and `BH_Write_EIO`. Folios hold circular `b_this_page` buffer lists.

Exported APIs include `bdev_getblk()`, `__bread_gfp()`, `__find_get_block()`, `__find_get_block_nonatomic()`, `submit_bh()`, `write_dirty_buffer()`, `sync_dirty_buffer()`, `block_read_full_folio()`, `block_write_begin()`, `generic_write_end()`, `block_write_full_folio()`, `block_truncate_page()`, `block_page_mkwrite()`, `try_to_free_buffers()`, `create_empty_buffers()`, `folio_alloc_buffers()`, `mark_buffer_dirty()`, and metadata-buffer helpers such as `mmb_init()`, `mmb_mark_buffer_dirty()`, `mmb_sync()`, `mmb_fsync()`, and `mmb_invalidate()`.

Local structures include the per-CPU `struct bh_lru` for buffer lookup caching, `struct bh_accounting` for live buffer-head accounting, and `struct postprocess_bh_ctx` for fscrypt/fsverity post-read work.

## Control Flow
Buffer lookup first checks the per-CPU LRU through `lookup_bh_lru()`, then falls back to `__find_get_block_slow()` over the block device page cache. If a block is absent, `bdev_getblk()` calls `__getblk_slow()`, which grows buffers on the target block-device folio using `grow_buffers()` and `grow_dev_folio()`.

Read paths submit individual buffer BIOs with `submit_bh()`. `block_read_full_folio()` maps missing buffers through `get_block`, zero-fills holes, marks async-read buffers, and ends the folio read when all buffers complete. Completion can route through fscrypt decryption and fsverity verification before `end_buffer_async_read()`.

Write paths allocate or map buffers in `__block_write_begin_int()`, commit copied ranges through `block_commit_write()`, and perform writeback through `__block_write_full_folio()`. Dirty buffers are locked, converted to async writes, and submitted with `submit_bh_wbc()`. On mapping errors, recovery writes any already mapped dirty buffers to avoid stale exposure.

Invalidation and reclaim paths use `block_invalidate_folio()`, `clean_bdev_aliases()`, and `try_to_free_buffers()` to discard buffers only when they are not dirty, locked, or referenced.

## Dependencies
This file depends on the block layer (`bio`, `blkdev`, crypto submission), page cache and folio APIs, writeback control, fscrypt, fsverity, memcg, per-CPU state, CPU hotplug, and VFS inode/mapping dirty-state helpers. Filesystems supply `get_block_t` callbacks for file block mapping.

## Integration Points
Filesystems integrate by wiring buffer helpers into address-space operations such as `read_folio`, `write_begin`, `write_end`, `writepage`, `bmap`, `page_mkwrite`, truncate, and fsync. The block device mapping integrates through `bdev->bd_mapping`. Metadata buffer tracking integrates with simple filesystems that need indirect blocks or directory blocks synced for fsync.

## Risks
Important risks are state races between folio dirty bits and per-buffer dirty bits, buffer lifetime races with `try_to_free_buffers()`, partial write handling, stale data exposure when new blocks are only partially written, and aliasing between filesystem buffers and block-device buffers. The code relies on precise locking with folio locks, `i_private_lock`, buffer locks, per-buffer uptodate locks, and writeback state. Error paths must preserve mapping errors and prevent dirty data loss.

## Test and Build Signals
Build coverage comes from kernel configurations that include buffer-head based filesystems, block devices, fscrypt, and fsverity. Runtime signals include successful mount/read/write/fsync/truncate workloads on ext2-like and other `get_block` filesystems, clean xfstests coverage for buffered writes, mmap dirtying, truncate races, read-after-hole behavior, and absence of buffer I/O errors in kernel logs. CPU hotplug and memory reclaim tests exercise LRU invalidation and buffer freeing.
