# Research: sources/linux/fs/direct-io.c

## Purpose
Implements the legacy block-device direct I/O engine used by filesystems through `__blockdev_direct_IO`. It maps user iterators to filesystem blocks, builds BIOs, submits synchronous or asynchronous direct reads/writes, handles holes and partial-block zeroing, waits for completions, and reports final I/O status.

## Important APIs/Data Structures
The main exported API is `__blockdev_direct_IO(struct kiocb *, struct inode *, struct block_device *, struct iov_iter *, get_block_t, dio_iodone_t, int flags)`. `struct dio_submit` holds submission-only state such as block geometry, current page segment, mapping progress, current BIO, and iterator page queue. `struct dio` carries completion-shared state: inode, operation flags, end_io callback, page pinning mode, BIO refcount/list, waiter, errors, result bytes, async state, and deferred completion work.

Important helpers include `dio_refill_pages`, `dio_get_page`, `get_more_blocks`, `submit_page_section`, `dio_send_cur_page`, `dio_new_bio`, `dio_bio_submit`, `dio_bio_end_io`, `dio_bio_end_aio`, `dio_await_completion`, `dio_complete`, and `dio_zero_block`.

## Control Flow
`__blockdev_direct_IO` validates zero-length reads and alignment, allocates a `dio`, optionally takes `i_rwsem` for `DIO_LOCKING` reads, samples `i_size`, decides sync versus async, initializes direct-I/O accounting, and computes dio-block geometry. It then starts a block plug and calls `do_direct_IO`.

`do_direct_IO` extracts user pages in batches, asks the filesystem `get_block` callback for mappings, handles unmapped holes by zero-filling reads or returning `-ENOTBLK` for write fallback, cleans block-device aliases for newly allocated blocks, performs start/end partial-block zeroing when using sub-fs-block alignment, and feeds page sections into deferred BIO assembly. BIO assembly coalesces contiguous logical and physical chunks, allocates BIOs sized by page count, pins pages when required, and submits them.

For synchronous I/O, completions queue BIOs onto `dio->bio_list`; the submitter waits and processes them. For asynchronous I/O, each BIO completion processes its BIO and decrements the shared refcount; the final completion either calls `dio_complete` directly or queues deferred work for O_DSYNC/fsync or stale page-cache invalidation. Completion combines transferred bytes, page faults, BIO errors, EOF-short-read adjustment, filesystem `end_io`, post-write invalidation, `inode_dio_end`, write sync, and kiocb completion.

## Dependencies
Depends on block layer BIO APIs, buffer_head block mapping conventions, `get_block_t`, `iov_iter_extract_pages`, page pin/unpin APIs, inode direct-I/O accounting, blk plugs, task I/O accounting, generic write sync, filemap writeback waits, page-cache invalidation helpers, and superblock DIO completion workqueue initialization.

## Integration Points
Filesystems call this helper from their direct-I/O paths, providing `get_block` and optional `end_io`. Truncate exclusion is coordinated through `inode_dio_begin/end` and, for `DIO_LOCKING`, `i_rwsem`. The block layer receives generated BIOs; the memory subsystem supplies and releases user pages; buffered I/O fallback is signaled by returning short success after `-ENOTBLK`.

## Risks
Alignment and partial-block zeroing are data-integrity sensitive, especially for newly allocated blocks and sub-block direct writes. Refcount transitions between submitter and BIO completions must be exact or async completion can double-complete or leak. `DIO_SKIP_HOLES` write fallback relies on stopping at unmapped buffers without exposing stale data. Page pin ownership differs between pinned and non-pinned iterators and must match BIO release paths. Deferred completion is required when filesystems need process context or page-cache invalidation after AIO writes.

## Test/Build Signals
Build signal is the exported `__blockdev_direct_IO` symbol and `dio_cache` module initialization. Runtime signals include aligned O_DIRECT reads/writes completing with correct byte counts, unaligned requests rejected or handled at device logical-block alignment, writes into holes falling back when requested, no leaked `i_dio_count`, async kiocb completion returning `-EIOCBQUEUED` only when BIO completion will finish, and correct behavior under page faults and BIO errors.
