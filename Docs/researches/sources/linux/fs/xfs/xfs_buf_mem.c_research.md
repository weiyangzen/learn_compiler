# Research: sources/linux/fs/xfs/xfs_buf_mem.c

## Purpose
Implements memory-backed XFS buffer targets for online fsck and other ephemeral btree users that need buffer-cache semantics without a block device.

## Important APIs/Data Structures
`xmbuf_alloc` creates an in-memory `struct xfs_buftarg` backed by a private shmem file. `xmbuf_free` tears it down. `xmbuf_map_backing_mem` maps a shmem folio directly into an `xfs_buf`. `xmbuf_verify_daddr` bounds-checks disk addresses against the shmem file limit. `xmbuf_finalize` discards stale folios or verifies buffer contents. `xmbuf_trans_bdetach` forcibly detaches transaction/log-item state from a memory buffer. `xmbuf_i_mutex_key` gives private shmem inodes a separate lockdep class.

## Control Flow
Allocation creates a shmem kernel file, sets its mapping to non-highmem GFP, stretches EOF to maximum file size, initializes a buftarg with no block device, and returns it. Mapping accepts only single-map, page-sized, page-aligned buffers and uses `shmem_get_folio` to obtain the folio. Finalization truncates stale ranges or runs the buffer verifier. Detach clears dirty/logged/stale log-item state and repeatedly calls transaction detach until the buffer no longer has a log item.

## Dependencies
Depends on shmem, folios/page cache, XFS buffer target initialization/destruction, transactions, buffer log items, tracepoints, and verifier error reporting.

## Integration Points
The buffer cache identifies memory targets by `bt_bdev == NULL`. Repair btrees can use ordinary buffer and transaction APIs while storing blocks in private shmem.

## Risks
Only `PAGE_SIZE` blocks and direct mapping are supported; highmem or multi-map buffers fail. Callers must provide concurrency control because VFS freezer and inode locks are bypassed. Detaching log items must not leak transaction references.

## Test/Build Signals
Requires `CONFIG_XFS_MEMORY_BUFS` and shmem support. Runtime signals include `trace_xmbuf_create/free`, successful online repair staging btrees, verifier failures from `xmbuf_finalize`, and clean folio truncation for stale buffers.
