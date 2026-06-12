# Research: sources/linux/fs/xfs/xfs_export.h

## Purpose
This header defines the XFS NFS/exportfs filehandle format contract and declares the inode lookup helper used by NFS and handle-based operations.

## Important APIs and Data Structures
- `struct xfs_fid64` is the packed 64-bit inode filehandle layout with inode, generation, parent inode, and parent generation fields.
- `XFS_FILEID_TYPE_64FLAG` marks NFS fileid types that carry 64-bit inode numbers.
- `xfs_nfs_get_inode` resolves a superblock, inode number, and generation into a VFS inode or stale/error pointer.

## Control Flow
There is no executable control flow in the header. It documents the five supported on-wire fileid formats and provides the constants used by `xfs_export.c` and handle decoding to distinguish 32-bit from 64-bit inode payloads.

## Dependencies
The declarations depend on VFS `struct inode` and `struct super_block` plus fixed-width integer types. Implementations depend on XFS inode cache and exportfs code.

## Integration Points
`xfs_export.c` uses this header to encode/decode NFS handles. `xfs_handle.c` uses `struct xfs_fid64` and `XFS_FILEID_TYPE_64FLAG` when translating XFS user handles through exportfs and when resolving handles directly through `xfs_nfs_get_inode`.

## Risks
The 64-bit flag is on-wire ABI and must not be renumbered. The comments warn that NFS fsid inode fields can remain 32-bit, so export configuration matters for filesystems with 64-bit inode numbers. Packed layout is required for stable handle interpretation.

## Test and Build Signals
Build tests should verify all users see the same packed layout. Functional tests should export XFS with small and large inode configurations, exercise subtree-check style parent handles, and confirm stale generation detection through `xfs_nfs_get_inode`.
