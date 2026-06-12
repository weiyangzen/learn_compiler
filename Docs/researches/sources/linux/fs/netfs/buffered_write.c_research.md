# Research: sources/linux/fs/netfs/buffered_write.c

## Purpose

`buffered_write.c` implements high-level netfs buffered write support. It copies user data into page-cache folios, supports large folios, tracks dirty subfolio ranges for streaming writes, handles write-through for synchronous writes, updates inode size heuristically, and provides the generic netfs `write_iter` and `page_mkwrite` helpers.

## Important APIs/Data Structures

- Exported APIs are `netfs_update_i_size()`, `netfs_perform_write()`, `netfs_buffered_write_iter_locked()`, `netfs_file_write_iter()`, and `netfs_page_mkwrite()`.
- Key structures are `struct netfs_inode`, `struct netfs_group`, `struct netfs_folio`, `struct netfs_io_request`, `struct writeback_control`, `struct folio`, `struct kiocb`, and `struct iov_iter`.
- Folio private state can hold a netfs group, `NETFS_FOLIO_COPY_TO_CACHE`, or a tagged `struct netfs_folio` describing streaming-write dirty offset/length.
- Filesystem hooks include `ctx->ops->update_i_size()` and optional `post_modify()`.

## Control Flow

`netfs_file_write_iter()` is the public write iterator. It rejects empty writes, dispatches to unbuffered I/O for `IOCB_DIRECT` or `NETFS_ICTX_UNBUFFERED`, otherwise starts netfs write serialization, runs `generic_write_checks()`, calls the locked buffered helper, ends serialization, and performs generic sync if needed.

`netfs_buffered_write_iter_locked()` removes file privileges, updates timestamps, and delegates to `netfs_perform_write()`. The main write loop faults in source pages first, grabs a folio sized for the remaining chunk, waits for writeback if folio private state exists, checks signal interruption, resolves netfs group conflicts by flushing existing content, and then chooses between simple uptodate copy, beyond-zero-point zero/copy/zero, whole-folio copy, local-cache prefetch/read-modify-write, new streaming write, streaming continuation, or flush-and-retry.

After copying, the code updates folio private/group state, traces the outcome, flushes dcache, updates inode size through `netfs_update_i_size()`, marks the folio dirty or advances a write-through request, rate-limits dirty pages, and returns either bytes written or an error. For synchronous writes, it begins a write-through request before the loop and finalizes it with `netfs_end_writethrough()`.

`netfs_page_mkwrite()` handles writable mmap faults. It locks and validates the folio, waits for writeback, flushes conflicting groups by requesting writeback and retry, adjusts private/group state, updates timestamps and modified-attribute state, and returns a VM fault code.

## Dependencies

The file depends on Linux page-cache, folio, writeback, dirty throttling, timestamp, privilege removal, mmap fault, and iterator helpers. Netfs dependencies include write-through helpers, `netfs_prefetch_for_write()` from `buffered_read.c`, dirty folio/group helpers, zero-point helpers, tracing, statistics, and optional FS-Cache cookie size updates under `CONFIG_FSCACHE`.

## Integration Points

Network filesystem file operations can use `netfs_file_write_iter()` as their generic write iterator or call `netfs_buffered_write_iter_locked()` when they own locking and group selection. Filesystems with snapshot or version groups pass `struct netfs_group` to keep dirty folios grouped and force writeback before mixing incompatible groups. The mmap path uses `netfs_page_mkwrite()` to keep page-cache dirtying coherent with netfs writeback.

## Risks

The streaming-write state tracks only one dirty range per folio, so overlapping or disjoint writes must flush before continuing; mistakes risk lost data. Group handling forbids mixing grouped and ungrouped writes and uses private folio state in several tagged forms, making misclassification dangerous. Partial user-copy failures must revert iterators correctly or return short writes without corrupting dirty range metadata. Synchronous write-through combines page-cache copying with immediate network/cache writeback and can return queued completions, so caller locking and completion expectations matter. Inode size and block estimates are provisional until server confirmation.

## Test/Build Signals

Build signals include `CONFIG_NETFS_SUPPORT` and `CONFIG_FSCACHE` matrix coverage. Runtime tests should cover buffered writes to uptodate and non-uptodate folios, full-folio writes, beyond-EOF writes, partial writes with `EFAULT`, dirty range continuation and conflict flushing, group changes, local-cache prefetch, `O_SYNC`/`IOCB_DSYNC` write-through, mmap `page_mkwrite`, direct/unbuffered fallback, and modified attribute propagation. Tracepoints and `NETFS_STATS` write counters provide additional signals.
