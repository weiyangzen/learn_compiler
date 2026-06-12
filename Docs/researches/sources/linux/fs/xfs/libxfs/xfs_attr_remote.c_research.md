# Research: sources/linux/fs/xfs/libxfs/xfs_attr_remote.c

## Purpose

This file manages remote XFS extended attribute values, which are attr values stored out of line in blocks mapped by the inode attribute fork. It computes remote block sizing, verifies remote value buffers, copies values in and out, allocates remote extents, invalidates cached buffers, and removes remote extents during delayed attr operations.

## Important APIs/Data Structures

- `xfs_attr3_rmt_buf_space` returns usable bytes per remote value block, subtracting `struct xfs_attr3_rmt_hdr` on CRC filesystems.
- `xfs_attr3_rmt_blocks` computes how many attr fork filesystem blocks are needed for a value. CRC filesystems need one header per contiguous block buffer.
- `xfs_attr3_rmt_buf_ops` defines remote value buffer read/write/structure verifiers.
- `xfs_attr_rmtval_get` reads mapped attr fork extents and copies remote value bytes into `args->value`.
- `xfs_attr_rmt_find_hole` finds unused attr fork logical space large enough for a remote value and stores it in `args->rmtblkno/rmtblkcnt`.
- `xfs_attr_rmtval_find_space` initializes delayed intent allocation state from the hole search.
- `xfs_attr_rmtval_set_blk` allocates one mapping chunk for a delayed attr remote value.
- `xfs_attr_rmtval_set_value` synchronously writes the remote value data to already allocated blocks.
- `xfs_attr_rmtval_invalidate`, `xfs_attr_rmtval_stale`, and `xfs_attr_rmtval_remove` invalidate cached remote buffers and unmap remote value extents.

## Control Flow

Remote reads start with logical attr fork block numbers from `xfs_da_args`. The code maps logical attr fork blocks to disk blocks with `xfs_bmapi_read`, reads buffers with remote buffer ops, verifies headers/CRCs where present, copies payload bytes while advancing offset and length counters, then releases each buffer.

Remote writes are split into allocation and data write phases. `xfs_attr_rmtval_find_space` chooses a logical hole and records allocation progress in `struct xfs_attr_intent`. `xfs_attr_rmtval_set_blk` allocates extents one mapping at a time so the higher-level attr state machine can roll transactions. Once allocated, `xfs_attr_rmtval_set_value` maps the extents, fills remote headers and payloads, zeroes tail space in the final block, and writes buffers synchronously.

Remote removal first invalidates any incore buffers for the mapped extents, then `xfs_attr_rmtval_remove` calls `xfs_bunmapi` to unmap blocks. If unmapping is incomplete, it returns `-EAGAIN` so the caller can reenter after a transaction roll.

## Dependencies

This file depends on XFS bmap mapping/unmapping, buffer cache, transaction state, mount geometry, attr/da args, attr intent state, health marking, CRC helpers, and trace/error infrastructure. It includes `xfs_bit.h` indirectly through XFS code dependencies but does not use bitmap helpers directly in the remote value paths shown.

## Integration Points

The remote value paths are called by leaf attr code when a value is too large to store locally in a leaf entry and by `xfs_attr.c` delayed state transitions. Remote block metadata is linked back into leaf entries by `xfs_attr3_leaf_clearflag` or `xfs_attr3_leaf_flipflags` after data writes complete. Health marking integrates with attr fork sickness if remote headers, maps, or buffers are corrupt.

## Risks

Remote value buffers must not enter normal metadata logging, because a maximally sized remote value plus per-block v5 headers can exceed log dirty-buffer limits. Correctness depends on synchronous data writes completing before incomplete flags are cleared. CRC remote headers must match block number, owner, logical offset, and byte count; mismatches indicate corruption and must not be ignored. Mapping code must reject delayed or hole start blocks where real allocated blocks are required. `-ENODATA` from disk IO is remapped to `-EIO` to avoid confusing media errors with xattr absence.

## Test/Build Signals

Useful tests cover remote values at and around local/remote thresholds, 64 KiB maximum values, CRC and non-CRC filesystems, fragmented attr fork mappings, crash recovery before and after incomplete flag clearing, stale buffer invalidation, repeated `-EAGAIN` unmap progress, and corruption injection for bad CRCs, owners, offsets, and block numbers.
