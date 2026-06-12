# Research: sources/linux/fs/nfs/export.c

## Purpose
`export.c` provides `exportfs` operations for re-exporting NFS-mounted filesystems. It encodes NFS inodes into export file handles, decodes those handles back to dentries, and obtains parent dentries through the server when supported.

## Important APIs and Data Structures
The exported integration object is `nfs_export_ops`, a `struct export_operations` with `.encode_fh`, `.fh_to_dentry`, `.get_parent`, and remote-filesystem-specific flags. Encoded handles contain high and low halves of the NFS fileid, inode file type, and an embedded server `struct nfs_fh` beginning at `EMBED_FH_OFF`. `nfs_exp_embedfh()` casts the raw fid buffer to the embedded filehandle location.

## Control Flow
`nfs_encode_fh()` computes the number of 32-bit words needed for the fileid/type prefix plus embedded NFS filehandle. If the caller-provided buffer is too small, it updates `*max_len` and returns `FILEID_INVALID`; otherwise it writes fileid, type, padding, and a copied server filehandle, then returns the encoded length.

`nfs_fh_to_dentry()` validates the raw fid length and type, reconstructs a minimal `nfs_fattr` with fileid and type, and first tries `nfs_ilookup()` with the embedded filehandle. If not cached, it calls the server `getattr` RPC, creates/gets the inode with `nfs_fhget()`, and returns a disconnected alias via `d_obtain_alias()`.

`nfs_get_parent()` requires protocol `lookupp` support. It asks the server for the parent filehandle and attributes, converts them through `nfs_fhget()`, and returns `d_obtain_alias()` for the parent inode.

## Dependencies
The file depends on the VFS exportfs layer, NFS filehandle and attribute helpers, protocol RPC operations from `NFS_SB(sb)->nfs_client->rpc_ops`, dcache alias creation, and tracing/debug macros. It uses `nfs_alloc_fattr_with_label()` so security labels are handled consistently with other NFS inode materialization paths.

## Integration Points
`nfs_export_ops` is attached to NFS superblocks so knfsd/exportfs can resolve file handles for NFS re-export. It integrates with inode cache lookup (`nfs_ilookup`), NFS inode instantiation (`nfs_fhget`), server attribute refresh (`getattr`), and parent lookup (`lookupp`). Export flags advertise remote filesystem constraints such as no subtree checking, no local locks, close-before-unlink, flush-on-close, and no atomic attributes.

## Risks
Subtree checking is intentionally disabled because parent filehandles are not embedded, reducing verification precision for exported subtrees. The encoded handle size depends on `struct nfs_fh` layout and server filehandle size; bounds checks must reject truncated or oversized fids. Stale server filehandles become errors from `getattr` or parent lookup. Re-export behavior can be constrained by servers lacking `lookupp`.

## Test and Build Signals
Build signals come from compiling NFS with exportfs support. Runtime checks include exporting an NFS mount, resolving file handles after cache eviction, parent lookup through `..`, stale filehandle behavior, oversized handle rejection, and re-export operations involving unlink/close/flush semantics. Tracepoint `trace_nfs_fh_to_dentry` helps diagnose decode failures.
