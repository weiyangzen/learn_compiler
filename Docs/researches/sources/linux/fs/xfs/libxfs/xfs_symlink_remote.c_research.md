# Research: sources/linux/fs/xfs/libxfs/xfs_symlink_remote.c

## Purpose
This file implements encoding, verification, reading, writing, conversion, and truncation of XFS remote symlink targets. Remote symlink blocks can carry CRC-enabled headers that record magic, offset, byte count, owner inode, UUID, block address, and LSN.

## Important APIs/Data Structures
- `xfs_symlink_blocks` computes how many filesystem blocks are needed after accounting for per-block symlink headers.
- `xfs_symlink_hdr_set` and `xfs_symlink_hdr_ok` write and validate per-buffer symlink headers.
- `xfs_symlink_buf_ops` supplies read/write/struct verifiers for remote symlink buffers.
- `xfs_symlink_local_to_remote` migrates inline fork data into a remote symlink block.
- `xfs_symlink_shortform_verify` checks in-memory inline symlink consistency.
- `xfs_symlink_remote_read`, `xfs_symlink_write_target`, and `xfs_symlink_remote_truncate` implement target IO and removal.

## Control Flow
Write paths first decide whether the target fits inline; otherwise they allocate mappings, get buffers, set CRC headers when enabled, copy chunks, tag buffers as symlink buffers, and log written ranges. Read paths map file blocks, read each buffer with symlink ops, validate header offset/length/owner for CRC filesystems, copy chunks into the caller buffer, and terminate the string. Truncation reads mappings, invalidates corresponding buffers in the transaction, then unmaps extents.

## Dependencies
The file depends on inode forks, bmap read/write/unmap APIs, transactions, buffer logging and verification, mount feature predicates, checksum helpers, health reporting, and constants from XFS format such as `XFS_SYMLINK_MAXLEN` and `struct xfs_dsymlink_hdr`.

## Integration Points
Namespace create/symlink code calls the target writer. Inode readlink paths call remote read. Inode cleanup/unlink paths call remote truncate. Buffer verifier declarations are exported through `xfs_shared.h`, and the function prototypes are declared in `xfs_symlink_remote.h`.

## Risks
Header byte counts and offsets must match chunking exactly or valid symlinks will be marked corrupt. The shortform verifier dereferences the byte after the target buffer by design, so callers must provide a null-terminated in-memory buffer. Remote truncation must invalidate buffers before unmapping to avoid stale metadata. Non-CRC filesystems bypass header verification and depend entirely on mapping and length correctness.

## Test/Build Signals
Signals include symlink buffer verifier errors, inode symlink sickness flags, readlink/write symlink tests across inline and remote thresholds, CRC and non-CRC filesystem coverage, and truncate/unlink tests that validate buffer invalidation and extent removal.
