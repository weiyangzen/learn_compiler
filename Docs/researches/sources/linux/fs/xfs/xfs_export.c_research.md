# Research: sources/linux/fs/xfs/xfs_export.c

## Purpose
This file implements XFS export operations for NFS and exportfs. It encodes file handles, resolves file handles back to dentries or parent dentries, validates inode generations, and forces metadata persistence for NFS commit operations.

## Important APIs and Data Structures
- `xfs_export_operations` is the exported `struct export_operations` table.
- `xfs_fs_encode_fh` emits 32-bit or 64-bit inode file handles, optionally including parent inode data.
- `xfs_nfs_get_inode` resolves inode number and generation into a live VFS inode.
- `xfs_fs_fh_to_dentry` and `xfs_fs_fh_to_parent` decode file handles.
- `xfs_fs_get_parent` resolves `..` using XFS directory lookup.
- `xfs_fs_nfs_commit_metadata` forces the inode's log state.

## Control Flow
Encoding chooses parent or non-parent formats, then upgrades to a 64-bit on-wire handle if the filesystem can contain inode numbers outside the 32-bit range. It checks the caller-provided handle buffer length before writing fields. Decoding validates the handle length for the requested fileid type, extracts inode and generation fields, calls `xfs_nfs_get_inode`, and wraps the result with `d_obtain_alias`.

`xfs_nfs_get_inode` rejects inode zero, uses `xfs_iget` with `XFS_IGET_UNTRUSTED`, maps stale/corrupt lookup errors to `-ESTALE`, reloads incomplete unlinked-list state if needed, checks the generation and private-inode status, and returns the VFS inode.

## Dependencies
The file depends on exportfs/NFS fileid formats, XFS inode cache lookup, directory lookup, log force, inode item state, pNFS hooks under `CONFIG_EXPORTFS_BLOCK_OPS`, and VFS dentry aliasing.

## Integration Points
The `xfs_export_operations` table is attached to the superblock export path. `xfs_handle.c` also relies on `xfs_nfs_get_inode` and the 64-bit XFS fileid format to resolve persistent XFS handles. Optional pNFS block operations plug into the same export table when enabled.

## Risks
Handle length validation is important because XFS treats generation zero as valid, so truncated parent handles must not silently default parent generation to zero. Exporting subdirectories with 64-bit inode filesystems can be problematic for older NFS filehandle/fsid layouts. Untrusted inode lookups must translate invalid or stale client-supplied handles without treating them as filesystem corruption.

## Test and Build Signals
Tests should cover 32-bit and 64-bit inode fileid encoding, parent filehandles, stale generation rejection, invalid inode numbers, unlinked inode reload failure, and NFS metadata commit forcing. Build coverage should include configurations with and without `CONFIG_EXPORTFS_BLOCK_OPS`.
