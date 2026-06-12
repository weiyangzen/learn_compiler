# Research: sources/linux/fs/netfs/misc.c

## Purpose
`misc.c` contains netfs utility operations for folio_queue buffers, dirty/writeback pinning, folio invalidation/release, subrequest iterator reset, collector wakeups, in-progress waits, and synchronous request waiting.

## Important APIs/Data Structures
- Exports `netfs_alloc_folioq_buffer()`, `netfs_free_folioq_buffer()`, `netfs_dirty_folio()`, `netfs_unpin_writeback()`, `netfs_clear_inode_writeback()`, `netfs_invalidate_folio()`, `netfs_release_folio()`, `netfs_wait_for_read()`, and `netfs_wait_for_write()`.
- Internal helpers include `netfs_reset_iter()`, `netfs_wake_collector()`, `netfs_subreq_clear_in_progress()`, `netfs_wait_for_in_progress_stream()`, and pause wait helpers.
- Uses `struct folio_queue`, `struct netfs_folio`, `struct netfs_group`, `struct netfs_io_request`, and `struct netfs_io_subrequest`.

## Control Flow
Buffer helpers allocate or free chains of folio queues and marked folios. Dirty/writeback functions pin FS-Cache cookies when writeback starts and unpin or clear them during write_inode/eviction. Invalidation trims or removes private netfs folio state and updates zero-point tracking. Release refuses dirty/private/private_2 folios, waits for deprecated private_2 when safe, and notifies FS-Cache page release. Completion helpers clear subrequest in-progress flags and wake the collector when the front subrequest or retry state changes. Wait helpers either let workqueue collection finish or run collection in the caller thread until the request completes.

## Dependencies
Depends on swap/pagecache helpers, folio_queue APIs, FS-Cache cookie helpers, read/write collector functions, wait queues, inode state bits, and tracepoints.

## Integration Points
Used broadly by read/write issue, retry, collect, and filesystem address_space operations. Filesystems expose `netfs_dirty_folio`, `netfs_invalidate_folio`, and `netfs_release_folio` through their aops when adopting netfs helpers.

## Risks
Source contains a duplicated `if (offset <= fstart)` line in `netfs_invalidate_folio()`, which appears to be an accidental duplicate and may cause compile failure depending on exact source preprocessing. Private folio metadata has multiple encodings (`netfs_folio`, group pointers, `NETFS_FOLIO_COPY_TO_CACHE`, deprecated PG_private_2), so misclassification can leak refs or drop dirty data. Wait/collector paths depend on memory barriers around in-progress flags.

## Test/Build Signals
Build should catch the duplicated conditional if present as raw source. Runtime signals include correct dirty pin/unpin behavior, no leaked `netfs_group` refs, release behavior under reclaim, and wait completion returning transferred bytes or stored errors.
