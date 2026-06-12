# Research: sources/linux/fs/xfs/xfs_buf.c

## Purpose
`xfs_buf.c` implements the XFS metadata buffer cache: buffer allocation, lookup, locking, read/write submission, verification, error handling, LRU reclaim, buffer target setup, and delayed-write queue submission.

## Important APIs/Data Structures
- `xfs_buf_cache` is the slab cache for `struct xfs_buf`.
- Buffer lookup/allocation flows use `xfs_buf_get_map`, `xfs_buf_read_map`, `xfs_buf_readahead_map`, `xfs_buf_get_uncached`, and `xfs_buf_read_uncached`.
- Reference and locking APIs include `xfs_buf_hold`, `xfs_buf_rele`, `xfs_buf_trylock`, `xfs_buf_lock`, and `xfs_buf_unlock`.
- I/O APIs include `xfs_bwrite`, `_xfs_buf_read`, `xfs_buf_submit`, `xfs_buf_iowait`, and `xfs_buf_ioend` helpers.
- Error and corruption APIs include `__xfs_buf_ioerror`, `xfs_buf_ioerror_alert`, `xfs_buf_ioend_fail`, and `__xfs_buf_mark_corrupt`.
- Buftarg lifecycle uses `xfs_alloc_buftarg`, `xfs_configure_buftarg`, `xfs_init_buftarg`, `xfs_buftarg_wait`, `xfs_buftarg_drain`, `xfs_destroy_buftarg`, and `xfs_free_buftarg`.
- Delayed write APIs include `xfs_buf_delwri_queue`, `xfs_buf_delwri_queue_here`, `xfs_buf_delwri_cancel`, `xfs_buf_delwri_submit_nowait`, and `xfs_buf_delwri_submit`.

## Control Flow
Buffer lookup verifies map bounds, obtains a per-AG reference for real devices, searches the buftarg rhashtable under RCU, locks an existing buffer or allocates/inserts a new one, and returns a locked reference. Allocation initializes lockref, semaphore, wait queues, LRU and log lists, maps, pins, and backing memory; backing memory may be kmalloc, a folio, vmalloc, or mapped in-memory buffer storage. Reads attach verifiers, submit if not already `XBF_DONE`, reverify cached buffers, and stale buffers on errors. Writes wait for pins, clear stale errors, verify write contents, bypass I/O for memory targets, or submit bios.

I/O completion converts bio status to buffer errors, runs verifier or iodone callbacks, handles transient and permanent write errors, queues work when completion cannot run inline, unlocks, and releases async references. Buftarg drain waits for readahead and workqueue completions, walks the LRU, frees dead buffers, and warns if permanent write failures were discarded. Delayed-write submission sorts by disk address, prepares queued buffers, skips pinned/locked buffers for nowait submission, or waits synchronously for all submitted I/O.

## Dependencies
The file depends on Linux rhashtable, list LRU/shrinker, lockref, semaphores, folios/vmalloc, bio submission, DAX, block-device geometry, XFS log shutdown state, buffer log items, verifier callbacks, per-AG references, memory-backed buffer targets, tracepoints, and errortag testing.

## Integration Points
Nearly all XFS metadata code obtains disk blocks through this buffer cache. Transactions attach buffer log items to `struct xfs_buf`; verifiers validate metadata types; scrub and repair can scan live buffers; mount config creates buftargs for devices; AIL and log forces use delayed-write queues to flush metadata.

## Risks
The buffer cache is highly concurrency-sensitive: RCU lookup, lockref lifetime, LRU isolation, stale buffer reuse, delwri queue references, async I/O references, and transaction pinning all interact. Error handling must avoid moving the log tail incorrectly during shutdown. Backing-memory choice must preserve alignment and direct-address assumptions. This snapshot contains apparent duplicated calls/declarations in `xfs_buf_get_map` and `xfs_configure_buftarg`, plus a malformed multiline alert string, all of which are build-risk signals.

## Test/Build Signals
Coverage should include cache hit/miss lookup, stale buffer reuse, incore lookup, read verification success/failure, read-ahead, uncached reads, synchronous/asynchronous writes, transient and permanent write errors, pin wait, delwri queue/cancel/submit paths, LRU shrink/drain, memory buftargs, DAX device setup, and shutdown behavior. Compile and static checks are especially important for the visible duplicate and malformed fragments in this snapshot.
