# Research: sources/linux/fs/ocfs2/export.c

## Purpose

`export.c` implements OCFS2 NFS export support. It encodes OCFS2 inode identities into file handles and resolves NFS file handles back into dentries while checking generation numbers and inode allocator state to reject stale handles.

## Important APIs/Data Structures

- `struct ocfs2_inode_handle` stores the inode block number and generation used in file handles.
- `ocfs2_encode_fh` writes child and optional parent identities into a `fid`-style raw handle.
- `ocfs2_fh_to_dentry` and `ocfs2_fh_to_parent` decode handles and call `ocfs2_get_dentry`.
- `ocfs2_get_parent` resolves `".."` from a directory inode under OCFS2 locks.
- `ocfs2_export_ops` exposes the VFS `export_operations` table.

## Control Flow

NFS handle encoding uses the inode's `ip_blkno` and `i_generation`. A non-connectable handle needs three 32-bit words: high block, low block, and generation. A connectable handle includes the same triplet for the parent and returns type `2`; insufficient buffer space marks the handle invalid and updates `max_len`.

Handle resolution rejects zero block numbers and malformed handle lengths. It first checks the inode cache through `ocfs2_ilookup`. If the inode is not cached, it takes the exclusive NFS sync lock, checks the inode allocator bit with `ocfs2_test_inode_bit`, and loads the inode with `ocfs2_iget`. The generation in the handle must match `inode->i_generation`; otherwise `-ESTALE` is returned.

Parent lookup takes the NFS sync lock, takes a metadata lock on the directory, resolves `".."` with `ocfs2_lookup_ino_from_name`, validates that the parent inode allocator bit is still set, and returns an alias dentry for the parent inode.

## Dependencies

This file depends on Linux exportfs APIs and OCFS2 inode, directory, allocation bitmap, dcache, and DLM glue helpers. It relies on `ocfs2_nfs_sync_lock` to synchronize against deletion and on `ocfs2_inode_lock` to safely inspect directory contents.

## Integration Points

The exported `ocfs2_export_ops` table is consumed by superblock/export setup outside this file. The NFS sync lock is provided by `dlmglue.c`. Inode lookup and allocator-bit checks integrate with inode and suballocator code. Directory parent resolution integrates with OCFS2 directory lookup.

## Risks

The key correctness risk is returning a live dentry for a stale NFS handle. This file mitigates that through allocator-bit checks and generation checks, but depends on deletion paths honoring the NFS sync lock. Parent lookup maps some low-level failures to `-ENOENT` or `-ESTALE`; incorrect mapping could cause confusing NFS client behavior. The file handle layout is compact and endian-converted manually, so field ordering must remain stable.

## Test/Build Signals

Build signals are successful compilation with `CONFIG_EXPORTFS` support. Runtime signals include NFS export mountability, stable file handles across remounts, `ESTALE` for deleted/reused inodes, correct parent traversal from NFS clients, and no races between unlink/delete and handle resolution during concurrent NFS access.
