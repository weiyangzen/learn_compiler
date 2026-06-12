# Research: sources/linux/include/linux/nfs_ssc.h

## Purpose
Declares support for NFS server-side copy (SSC), including client operation registration and helpers for opening/closing source files through NFSv4.2 copy infrastructure.

## Important APIs/Data Structures
`nfs_ssc_client_ops_tbl` is the global client ops table. `nfs4_ssc_client_ops` provides NFSv4 SSC open/close operations. `nfs_ssc_client_ops` provides generic superblock deactivation behavior. `nfs_ssc_client_ops_tbl` stores registered ops pointers. `nfsd4_ssc_umount_item` tracks delayed unmount/deactivation work.

## Control Flow
NFSv4.2 SSC code registers client ops, opens a source file for copy, closes it after use, and may defer superblock deactivation through work/list state. Disabled or missing ops return NULL/no-op through inline helpers.

## Dependencies
Uses file, vfsmount, nfs_fh, nfs_fattr, super_block, work, list, and spinlock types from NFS/VFS context.

## Integration Points
Connects NFS client-side mount/open mechanics with NFS server copy offload paths.

## Risks
Operations are optional; callers must handle absent ops. Source file and superblock lifetimes cross client/server boundaries, making reference and delayed unmount handling important.

## Test/Build Signals
Build with NFSv4.2 SSC support and without it. Tests should cover copy offload open/close, unregister while idle, deferred unmount work, and fallback when SSC ops are unavailable.
