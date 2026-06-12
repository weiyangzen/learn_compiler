# Research: sources/linux/fs/jfs/jfs_extent.h

## Purpose

`jfs_extent.h` is the small public interface for JFS extent allocation and recording helpers.

## Important APIs/data structures

- `INOHINT(ip)` computes a block allocation hint from the inode's own disk inode extent descriptor.
- `extAlloc` allocates file data extents and records them in an xtree.
- `extHint` derives a useful previous-extent hint for a byte offset.
- `extRecord` records an extent state update, such as converting a not-recorded extent.
- The APIs operate on `struct inode` and `xad_t`, tying VFS inodes to JFS extent descriptors.

## Control flow

Callers typically ask `extHint` for a previous-page hint, pass that `xad_t` to `extAlloc`, then use the returned `xad_t` to map/write data. If an extent was allocated as not recorded, `extRecord` later updates the xtree state.

## Dependencies

The header assumes `JFS_IP`, `pxd_t`/`xad_t` helpers such as `addressPXD` and `lengthPXD`, and kernel inode declarations are available through the including translation unit.

## Integration points

- Used by JFS file I/O and mapping code.
- Indirectly integrates with quota, block-map allocation, xtree metadata, and transaction commit logic implemented in `jfs_extent.c`.

## Risks

- `INOHINT` assumes `ixpxd` is valid and non-empty; using it before inode map initialization would produce bad hints.
- The bool parameter to `extAlloc` controls not-recorded state and must match caller write semantics.
- Public prototypes expose 64-bit block/page offsets, so truncation by callers would be dangerous.

## Test/build signals

- Build signal: callers must include the needed JFS type definitions before this header.
- Runtime signal: successful file growth, sparse-file writes, not-recorded extent conversion, and behavior under ENOSPC/quota failure.
