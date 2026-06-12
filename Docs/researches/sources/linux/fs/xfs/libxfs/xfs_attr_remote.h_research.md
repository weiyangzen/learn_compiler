# Research: sources/linux/fs/xfs/libxfs/xfs_attr_remote.h

## Purpose

This header declares the remote extended attribute value helpers used by XFS attr update and lookup code. Remote values are out-of-line attr payloads stored in blocks mapped by the inode attr fork.

## Important APIs/Data Structures

- `xfs_attr3_rmt_blocks` computes the remote block count needed for an attribute value length.
- `xfs_attr3_max_rmt_blocks` is an inline helper for the maximum remote block count for `XFS_XATTR_SIZE_MAX`.
- `xfs_attr_rmtval_get` retrieves a remote value into the caller-provided buffer.
- `xfs_attr_rmtval_stale` marks an incore remote value buffer stale for a mapped extent.
- `xfs_attr_rmtval_invalidate` invalidates all cached buffers for a remote value before removal.
- `xfs_attr_rmtval_remove` unmaps remote value blocks as part of a delayed attr intent.
- `xfs_attr_rmt_find_hole` locates logical attr fork space for a remote value.
- `xfs_attr_rmtval_set_value`, `xfs_attr_rmtval_set_blk`, and `xfs_attr_rmtval_find_space` support delayed allocation and synchronous writing of remote attr data.

## Control Flow

Callers first determine whether a value is remote using leaf entry sizing. For remote creation, they find a hole, allocate blocks incrementally through delayed intent state, write the value, and only then clear the leaf incomplete flag. For remote lookup, they use leaf entry metadata to set `rmtblkno`, `rmtblkcnt`, and `rmtvaluelen`, then call `xfs_attr_rmtval_get`. For removal, they invalidate cached buffers and repeatedly call `xfs_attr_rmtval_remove` until it finishes.

## Dependencies

The header depends on `struct xfs_mount`, `struct xfs_da_args`, `struct xfs_inode`, `struct xfs_attr_intent`, `struct xfs_bmbt_irec`, and `xfs_buf_flags_t` being visible to including files. It also relies on `XFS_XATTR_SIZE_MAX` for the maximum remote size helper.

## Integration Points

`xfs_attr.c` uses these APIs in delayed set/replace/remove state transitions. `xfs_attr_leaf.c` uses the sizing helper to decide whether a leaf entry stores the value locally or remotely and records remote metadata in leaf entries after successful writes.

## Risks

These declarations expose routines with strict sequencing requirements. Allocating or writing remote data without matching incomplete-flag handling can expose stale or partial attr values after a crash. Removal callers must handle `-EAGAIN` from unmap progress. The maximum block helper is tied to the same size limit used by xattr APIs and must remain consistent with remote buffer header overhead.

## Test/Build Signals

Build signals are clean prototype matches between remote implementation and attr/leaf callers. Runtime tests should cover remote get, create, replace, remove, maximum-size values, allocation retry/transaction roll behavior, and corruption handling in remote buffer verification.
