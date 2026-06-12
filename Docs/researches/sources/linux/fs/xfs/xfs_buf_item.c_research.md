# Research: sources/linux/fs/xfs/xfs_buf_item.c

## Purpose
Implements the in-core XFS buffer log item used by transactions to describe dirty metadata buffer regions, stale buffer cancellation, ordered buffers, pin/unpin lifetime, AIL pushback, and final buffer/log-item release.

## Important APIs/Data Structures
The central object is `struct xfs_buf_log_item`, allocated from `xfs_buf_item_cache` and attached through `bp->b_log_item`. Public entry points include `xfs_buf_item_init`, `xfs_buf_item_put`, `xfs_buf_item_log`, `xfs_buf_item_dirty_format`, `xfs_buf_item_done`, and `xfs_buf_inval_log_space`. The local `xfs_buf_item_ops` table supplies transaction callbacks for size, format, pin, unpin, release, commit, and push. `bli_formats` holds one `struct xfs_buf_log_format` per buffer map segment, and each format has a bitmap of dirty `XFS_BLF_CHUNK` regions.

## Control Flow
Initialization allocates a log item, builds format records from the buffer maps, and holds the buffer. Logging marks byte ranges dirty in segment-relative bitmaps. Commit sizing/formatting emits one format vector plus vectors for contiguous dirty chunk runs, except stale buffers emit cancellation formats and ordered buffers reserve no payload vectors. Pinning takes both buffer and log-item references; unpin drops them, handles stale completion, and simulates I/O failure during aborts. Release detaches transaction state, frees clean unreferenced items, leaves dirty items in the AIL, and handles stale/aborted cleanup.

## Dependencies
Depends on XFS transaction/log internals, buffer cache APIs, AIL helpers, inode and quota I/O completion hooks, bitmap helpers, tracepoints, and verifier/error helpers.

## Integration Points
Transactions call the `xfs_item_ops` hooks through the generic log item layer. Buffer writeback and shutdown paths call `xfs_buf_item_done` and iodone helpers. Recovery consumes the emitted `xfs_buf_log_format` records in `xfs_buf_item_recover.c`.

## Risks
The lifetime rules are delicate because AIL, transaction, pin, and buffer references overlap. Stale buffers must retain cancellation state until all users are done. Dirty bitmap math must stay aligned with `XFS_BLF_CHUNK`, buffer maps, and log vector sizes. Ordered and inode-allocation buffers have special replay semantics that can corrupt recovery if flags are mishandled.

## Test/Build Signals
Build signals include callback signature consistency with `struct xfs_item_ops` and visible `xfs_buf_item_cache`. Runtime signals include transaction commit/recovery of metadata buffers, AIL push behavior, verifier failures under `DEBUG_EXPENSIVE`, and tracepoints for size, format, pin, unpin, stale, push, and release.
