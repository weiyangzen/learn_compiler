# Research: sources/linux/fs/nfs/direct.c

## Purpose
`direct.c` implements uncached NFS I/O for `O_DIRECT` and NFS-backed swap I/O. It bypasses the page cache for data transfer while still coordinating with NFS open contexts, lock contexts, pageio batching, pNFS data-server commit tracking, write stability, and VFS direct-I/O completion rules.

## Important APIs and Data Structures
The main public entry points are `nfs_file_direct_read()`, `nfs_file_direct_write()`, `nfs_swap_rw()`, `nfs_dreq_bytes_left()`, `nfs_init_directcache()`, and `nfs_destroy_directcache()`. Internal completion behavior is provided by `nfs_direct_read_completion_ops`, `nfs_direct_write_completion_ops`, and `nfs_direct_commit_completion_ops`.

`struct nfs_direct_req` is the central state object allocated from `nfs_direct_cachep`. It holds the target inode, open and lock contexts, optional async `kiocb`, completion, kref, direct I/O in-flight counter, requested range, completed byte count, max valid count after truncation/error, error status, pNFS commit state for MDS/DS, work item, and spinlock.

## Control Flow
`nfs_file_direct_read()` allocates a direct request, attaches open/lock context, starts direct I/O exclusion unless it is swap I/O, and calls `nfs_direct_read_schedule_iovec()`. The scheduler pins iterator pages in `rsize` chunks, builds `nfs_page` requests, submits them through a read pageio descriptor, and ends the direct I/O if no bytes were started. Completion callbacks count successful bytes, handle EOF or error truncation, dirty user-backed pages when required, release requests, and complete the direct request when the last pageio header finishes.

`nfs_file_direct_write()` runs generic write checks unless swap I/O bypasses them, allocates the direct request, initializes DS commit info, and calls `nfs_direct_write_schedule_iovec()` with stable or conditional-stable flush mode. The write scheduler pins pages in `wsize` chunks, creates locked `nfs_page` requests, and submits through pageio. Soft `-EAGAIN` style errors defer remaining requests to the commit/reschedule list. After submission, the caller invalidates overlapping page-cache pages for ordinary direct writes, waits for synchronous completion, advances `ki_pos`, runs `generic_write_sync()`, reverts unconsumed iterator bytes, and invalidates fscache state.

Write completions update byte counts, grow cached inode size locally when appropriate, mark unstable writes for commit, and queue work on `nfsiod_workqueue`. The work item chooses between commit scheduling, write rescheduling, or cleanup based on `dreq->flags`. Commit completion verifies write verifiers, reschedules requests after server reboot or DS mismatch, truncates the visible byte count on fatal errors, and completes the request when commit accounting drains.

## Dependencies
The file depends on the NFS pageio layer (`nfs_pageio_init_read/write`, `nfs_pageio_add_request`, `nfs_pageio_complete`), request lifecycle helpers, pNFS commit helpers, fscache invalidation, VFS iterator page pinning, direct I/O inode accounting, generic write checks/sync, SUNRPC workqueues, and NFS lock/open contexts. It also uses inode invalidation and statistics helpers from `internal.h`, `iostat.h`, `pnfs.h`, `fscache.h`, and `nfstrace.h`.

## Integration Points
`file.c` routes `IOCB_DIRECT` reads and writes to these entry points, and swap activation routes address-space swap I/O to `nfs_swap_rw()`. The direct request participates in pNFS commit recovery by embedding `mds_cinfo` and `ds_cinfo`. Async direct I/O integrates with `ki_complete`, while sync direct I/O waits on the direct request completion. Pageio completion callbacks are registered per direct I/O operation so the normal NFS read/write engine can drive direct completions.

## Risks
The lifetime model is complex: `kref`, `io_count`, inode direct-I/O accounting, page pins, lock contexts, and pageio headers all have independent release paths. Partial success must report bytes rather than late errors, and `iov_iter_revert()` must match uncompleted bytes. Unstable writes require correct commit verifier handling or data can be reported stable incorrectly. Rescheduling must avoid double-freeing page requests or losing requests held on commit lists. Direct writes intentionally invalidate overlapping page cache only after submission, so coherency depends on `nfs_start_io_direct()`/`nfs_end_io_direct()` exclusion with cached I/O.

## Test and Build Signals
Build signals include compiling with NFS direct I/O, pNFS, and swapfile support. Runtime checks should cover sync and async `O_DIRECT` reads/writes, short reads at EOF, partial server errors, unstable write commits, data-server reboot/verifier mismatch rescheduling, page-cache invalidation after direct writes, swapfile reads/writes, and cancellation by signals. Tracing hooks such as `trace_nfs_direct_*` and byte counters (`NFSIOS_DIRECTREADBYTES`, `NFSIOS_DIRECTWRITTENBYTES`) are useful validation signals.
