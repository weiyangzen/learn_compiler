# Research: sources/linux/fs/xfs/xfs_buf_mem.h

## Purpose
Declares the optional memory-backed XFS buffer target interface used by in-memory buffer-cache users.

## Important APIs/Data Structures
Defines `XMBUF_BLOCKSIZE` and `XMBUF_BLOCKSHIFT` as page-sized block constants. When `CONFIG_XFS_MEMORY_BUFS` is enabled, `xfs_buftarg_is_mem` identifies memory targets by a NULL block device, and the header declares `xmbuf_alloc`, `xmbuf_free`, `xmbuf_verify_daddr`, `xmbuf_trans_bdetach`, `xmbuf_finalize`, and `xmbuf_map_backing_mem`. Without the config, target detection and address verification collapse to false stubs, while `xmbuf_map_backing_mem` remains declared for shared buffer code.

## Control Flow
The header itself has no runtime flow. It gates memory-buffer support at compile time and supplies no-op behavior for callers that must compile without the feature.

## Dependencies
Uses XFS mount, buftarg, transaction, buffer, and disk-address types from including files. The implementation depends on shmem and buffer-cache internals.

## Integration Points
Included by buffer-cache code and memory-backed buffer implementation. It lets common code query whether a target is memory backed and call specialized mapping/finalization logic without exposing shmem details.

## Risks
The `bt_bdev == NULL` test is the ABI between memory buftargs and the rest of XFS; other code must not create disk targets with NULL bdev accidentally. Feature-disabled stubs must keep callers from assuming memory buffers are available.

## Test/Build Signals
Builds should pass with and without `CONFIG_XFS_MEMORY_BUFS`. Runtime coverage is online repair or other xmbuf users allocating targets, mapping page-sized buffers, and finalizing or freeing them cleanly.
