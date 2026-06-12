# Research: sources/linux/fs/xfs/libxfs/xfs_symlink_remote.h

## Purpose
This header declares the remote symlink helper API used to calculate storage, encode/decode CRC headers, move symlink data between inline and remote formats, verify inline data, read/write targets, and truncate remote symlink blocks.

## Important APIs/Data Structures
- `xfs_symlink_blocks` exposes block-count calculation for a path length.
- `xfs_symlink_hdr_set` and `xfs_symlink_hdr_ok` expose header encode/check helpers.
- `xfs_symlink_local_to_remote` is a conversion callback for moving fork-local data into a buffer.
- `xfs_symlink_shortform_verify` verifies inline symlink data.
- `xfs_symlink_remote_read`, `xfs_symlink_write_target`, and `xfs_symlink_remote_truncate` are the main remote target operations.

## Control Flow
The header contains declarations only. Callers use the APIs as part of symlink create, read, conversion, and removal flows, with transactions supplied for mutating operations.

## Dependencies
It depends on forward-visible XFS types such as mount, inode, transaction, buffer, ifork, inode number, filesystem block, and fail address. Concrete structure definitions come from included XFS headers in callers.

## Integration Points
Implemented by `xfs_symlink_remote.c`, included by symlink-related inode and namespace code, and indirectly connected to buffer verification through `xfs_symlink_buf_ops` in `xfs_shared.h`.

## Risks
The API exposes low-level byte counts and owner/offset fields; callers must pass the same owner and chunking parameters during read verification that were used during write. Mutating APIs require appropriate inode locking and transaction context even though the header does not enforce this.

## Test/Build Signals
Compile tests catch signature drift. Runtime coverage should include inline-to-remote conversion, remote target reads, writes spanning multiple blocks, and truncation.
