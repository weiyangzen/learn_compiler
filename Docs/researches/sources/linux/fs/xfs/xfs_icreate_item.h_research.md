# Research: sources/linux/fs/xfs/xfs_icreate_item.h

## Purpose
`xfs_icreate_item.h` declares the in-memory inode-create log item and the API for logging inode chunk creation in a transaction.

## Important APIs/Data Structures
- `struct xfs_icreate_item` contains the common `xfs_log_item` plus the on-log `xfs_icreate_log` format payload.
- `xfs_icreate_cache` is the external slab cache used by the implementation.
- `xfs_icreate_log` is the public helper to add an inode-create item to a transaction.

## Control Flow
- Inode allocation code calls `xfs_icreate_log` after allocating a chunk so that the transaction captures initialization metadata.
- The log item then follows normal transaction formatting, commit, and release flow.
- Recovery support is implemented in the C file and registered through log recovery item ops.

## Dependencies
- Depends on `struct xfs_trans`, AG number/block types, and `struct xfs_icreate_log` from XFS format/log headers.
- Requires log item infrastructure from surrounding includes.

## Integration Points
- Used by XFS inode allocation code and log recovery.
- The slab cache pointer is initialized by broader XFS cache setup code outside this file subset.

## Risks
- Callers must pass geometry-consistent count, inode size, AG block, length, and generation because the log item is replayed directly into inode buffers.
- This header does not validate arguments; all validation occurs at runtime in logging callers or recovery.

## Test/Build Signals
- Prototype and struct layout must match `xfs_icreate_item.c`.
- Build coverage should ensure callers include this header rather than duplicating the struct.
