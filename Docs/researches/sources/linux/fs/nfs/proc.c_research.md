# Research: sources/linux/fs/nfs/proc.c

## Purpose
This file implements the NFSv2 client RPC operation table. It adapts generic VFS/NFS client operations to the NFSv2 wire procedures, including root discovery, attributes, lookup, create/remove/rename/link/symlink/mkdir/rmdir/mknod, readdir, statfs/fsinfo/pathconf, page I/O callbacks, and lock manager integration.

## Important APIs/data structures
- `nfs_v2_clientops` is the exported `struct nfs_rpc_ops` instance for protocol version 2.
- `struct nfs_createdata` packages create-like arguments, returned filehandle, and attributes.
- Per-operation RPC wrappers use `struct rpc_message`, `nfs_procedures[NFSPROC_*]`, `nfs_fh`, `nfs_fattr`, and version-specific argument/result structs.
- `nfs_dir_inode_operations` and `nfs_file_inode_operations` connect NFSv2 objects to common VFS handlers.
- Read/write callback hooks set `NFSPROC_READ` and `NFSPROC_WRITE`; commit hooks call `BUG()` because NFSv2 has no separate COMMIT.

## Control flow
Mount setup calls `nfs_proc_get_root`, which issues GETATTR and STATFS, retrying with the default client if mount authentication differs. VFS operations enter common NFS code, which dispatches through `nfs_v2_clientops` into the static functions here. Directory mutation operations issue a synchronous RPC, mark the parent for revalidation, then instantiate or invalidate dentries. Read/write page I/O is split between generic pageio code and callbacks here: `nfs_read_done` refreshes attributes and synthesizes EOF, while `nfs_write_done` treats NFSv2 writes as file-sync and updates inode writeback state.

## Dependencies
The file depends on SunRPC client APIs, NFSv2 XDR/procedure tables, common NFS inode/dentry/page helpers, lockd (`nlmclnt_proc`), and internal NFS client headers. It assumes NFSv2 protocol limits such as `NFS2_MAXPATHLEN`, `NFS2_MAXNAMLEN`, 32-bit lock offsets, and lack of access/delegation/commit semantics.

## Integration points
`nfs_v2_clientops` is consumed by mount/server creation and all generic NFS client paths via `NFS_PROTO(inode)`. It integrates with `unlink.c` through unlink/rename setup and completion callbacks, with `read.c`/`write.c` through pageio callbacks, with lockd for byte-range locks, and with superblock mounting through `nfs_try_get_tree`.

## Risks
The code is constrained by old protocol behavior: no ACCESS call, no COMMIT, limited path and lock offset ranges, and create-based mknod emulation. Several operations rely on post-RPC cache revalidation rather than returned attributes. The symlink path intentionally instantiates via later lookup because NFSv2 SYMLINK returns no filehandle or attributes.

## Test/build signals
Build coverage requires `CONFIG_NFS_V2`-capable client code. Functional signals include successful NFSv2 mount, create/mknod/symlink/link/rename/remove/readdir/statfs tests, lock tests via lockd, and page read/write workloads that exercise `read_done` and `write_done`. Protocol regressions often surface as stale dentries, incorrect EOF handling, or lock range `-EINVAL` failures.
