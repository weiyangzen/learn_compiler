# Research: sources/linux/fs/fuse/file.c

## Purpose

`file.c` implements FUSE regular-file behavior for the VFS: open/release, cached and direct reads/writes, writeback, readahead, mmap, fsync/flush, file locking, polling, splice, bmap, lseek, fallocate, and copy-file-range. It converts file operations into FUSE protocol requests and coordinates those requests with page cache, writeback cache, DAX, passthrough, direct I/O, async I/O completion, and inode attribute invalidation.

## Important APIs and data structures

- `struct fuse_file` is allocated by `fuse_file_alloc()` and owns a userspace file handle (`fh`), kernel handle (`kh`), open flags, poll waitqueue/RB-tree node, writeback list node, passthrough state, and release argument storage.
- `struct fuse_io_priv`, `struct fuse_io_args`, `struct fuse_args_pages`, and `struct fuse_folio_desc` carry split read/write request state for direct I/O, cached I/O, readahead, and writeback.
- `struct fuse_writepage_args` wraps a writeback request, queued-write list entry, inode pointer, and sync bucket reference.
- `fuse_file_operations` installs regular-file methods: llseek, read/write iter, mmap, open, flush, release, fsync, POSIX locks, flock, splice, ioctl, poll, fallocate, copy-file-range, and lease handling.
- `fuse_file_aops` installs address-space operations for folio read, readahead, writepages, launder, dirty/release/invalidate/migrate folio, bmap, and direct I/O.
- Exported helpers include `fuse_do_open()`, `fuse_sync_release()`, `fuse_lock_owner_id()`, `fuse_fsync_common()`, `fuse_read_args_fill()`, `fuse_direct_io()`, `fuse_write_update_attr()`, `fuse_flush_writepages()`, `fuse_write_inode()`, `fuse_notify_poll_wakeup()`, and `fuse_init_file_inode()`.

## Control flow

Open begins in `fuse_open()`, which validates the inode, handles atomic truncate with writeback/DAX serialization, sends `FUSE_OPEN` through `fuse_do_open()`/`fuse_file_open()`, and finishes with `fuse_finish_open()`. `fuse_finish_open()` opens the negotiated I/O mode, applies stream/nonseekable behavior, and links writable writeback-cache files onto the inode write-file list. `fuse_file_open()` also handles `FUSE_OPEN`/`FUSE_OPENDIR` `-ENOSYS` by setting `no_open` or `no_opendir`.

Release is staged by `fuse_prepare_release()`, which removes writeback and poll registrations, releases passthrough state, fills `FUSE_RELEASE` or `FUSE_RELEASEDIR`, and optionally holds an inode reference until completion. `fuse_file_put()` either sends release synchronously, queues it in the background, or suppresses it when the server lacks open/release support. `fuse_release()` flushes writeback-cache dirty state before the final release.

Read paths choose among passthrough, DAX, direct I/O, and cached I/O in `fuse_file_read_iter()`. Cached reads call `fuse_cache_read_iter()`, `fuse_read_folio()`, and `fuse_readahead()`, which build `FUSE_READ` requests with `fuse_read_args_fill()` and update short-read/page-cache state. Direct reads use `fuse_direct_IO()` and `fuse_direct_io()`, which split a user iterator into page-backed FUSE requests, optionally submit asynchronously, and complete through `fuse_aio_complete_req()`.

Write paths are similarly selected by `fuse_file_write_iter()`. Cached writes run through `fuse_cache_write_iter()` and iomap write helpers, with `fuse_perform_write()` filling pages and sending `FUSE_WRITE` through `fuse_send_write_pages()`. Direct writes use pinned user pages and `fuse_direct_io()`. Successful writes update local size and invalidate cached attributes through `fuse_write_update_attr()` and `fuse_invalidate_attr_mask()`.

Writeback is coordinated around `fi->writectr`, `fi->queued_writes`, `fi->write_files`, and `fc->curr_bucket`. `fuse_writepages()` walks dirty folios using iomap writeback callbacks, creates or extends `fuse_writepage_args`, queues writes when the inode is in `FUSE_NOWRITE`, sends background `FUSE_WRITE` requests, and completes with `fuse_writepage_end()`. `fuse_flush_writepages()` drains queued writes after truncation/fsync serialization.

Synchronization and metadata operations use protocol feature fallbacks. `fuse_flush()` writes dirty inode data, checks mapping errors, sends `FUSE_FLUSH` unless `no_flush`, and invalidates block counts for writeback cache. `fuse_fsync()` waits on file data, syncs FUSE writepages, checks writeback errors, syncs metadata, then sends `FUSE_FSYNC` unless `no_fsync`. `fuse_file_fallocate()` and `fuse_copy_file_range()` flush overlapping cache ranges, send protocol requests, update size/mtime, and fall back on unsupported operations.

Memory mapping uses `fuse_file_mmap()` to select DAX, passthrough, direct-I/O-allow-mmap, or cached mmap behavior. The VMA close and page-mkwrite paths maintain cache I/O mode references and writeback coherency.

Locking and notification paths send `FUSE_GETLK`, `FUSE_SETLK`, `FUSE_SETLKW`, `FUSE_POLL`, `FUSE_BMAP`, and `FUSE_LSEEK` when supported, with local fallbacks for unsupported locks, poll, bmap, and lseek. Poll waiters are indexed by `fuse_file.kh` in `fc->polled_files`; `fuse_notify_poll_wakeup()` finds the entry and wakes its waitqueue.

## Dependencies

This file depends on `fuse_i.h` for core request, mount, connection, inode, and file structures. It calls directory/inode helpers such as `fuse_do_setattr()`, `fuse_update_attributes()`, `fuse_invalidate_attr_mask()`, `fuse_flush_time_update()`, `fuse_set_nowrite()`, and `fuse_release_nowrite()`. It uses DAX helpers when configured, passthrough helpers when configured, ioctl helpers from another FUSE file, iomap, page cache, file locking, splice, polling, task I/O accounting, and standard VFS/file APIs.

## Integration points

- `inode.c` assigns `fuse_file_operations` and `fuse_file_aops` through `fuse_init_file_inode()`.
- `dir.c` uses file helpers for directory open/release/fsync and setattr writeback serialization.
- Request transport code consumes `struct fuse_args` and `struct fuse_args_pages` built here and calls async completion callbacks.
- Notification code calls `fuse_notify_poll_wakeup()` for `FUSE_NOTIFY_POLL`.
- The writeback sync bucket maintained in `inode.c` superblock sync code is incremented/decremented by writeback requests here.
- Passthrough, DAX, io_uring, and CUSE consumers rely on exported direct/open/release helpers.

## Risks

- The file has multiple I/O modes with different locking and cache rules; regressions can corrupt data if cached, direct, DAX, mmap, and passthrough paths diverge.
- Async direct I/O completion must correctly combine split request results, short reads, extending writes, errors, and `-EIOCBQUEUED` behavior.
- Writeback cache serialization around `FUSE_NOWRITE`, truncate, fsync, page faults, and writepages is high risk for deadlock or stale page-cache data.
- Release is delayed when I/O references remain; incorrect reference handling can leak file handles, drop release requests, or use freed inodes.
- Fallback flags such as `no_fsync`, `no_flush`, `no_lock`, `no_flock`, `no_bmap`, `no_lseek`, `no_poll`, `no_fallocate`, and copy-file-range flags alter future behavior after `-ENOSYS`.
- Poll registration uses an RB tree keyed by kernel handle; release must remove entries before waitqueue wakeup and free.
- `copy_file_range()` and `fallocate()` deliberately invalidate destination cache ranges and have edge-case risks with concurrent mmap writes.

## Test/build signals

- Build signals include successful compilation against iomap, folio, splice, filelock, poll, DAX, passthrough, and FUSE protocol definitions under relevant kernel configs.
- Open/release tests should cover `FUSE_OPEN`, no-open fallback, `FOPEN_KEEP_CACHE`, `FOPEN_DIRECT_IO`, stream/nonseekable flags, atomic truncate, and release after outstanding I/O.
- I/O tests should cover cached read/write, readahead, short reads, direct read/write, async direct I/O, extending writes, splice, mmap writes, and passthrough/DAX variants when enabled.
- Writeback tests should exercise writepages batching, fsync, flush, truncate while dirty, `FUSE_NOWRITE` queuing, writeback errors, and syncfs bucket waits.
- Metadata operation tests should cover fallocate modes, copy-file-range 64-bit and legacy fallback, bmap, lseek `SEEK_DATA`/`SEEK_HOLE`, and unsupported `-ENOSYS` transitions.
- Locking/poll tests should exercise POSIX locks, flock emulation, lock owner scrambling, poll notification registration/wakeup, and release cleanup.
