# Research: sources/linux/fs/nfs/nfs3proc.c

## Purpose
`nfs3proc.c` implements client-side NFSv3 procedure stubs and the `nfs_v3_clientops` operation table. It adapts VFS/NFS core requests into NFSv3 RPC calls, handles retries and inode attribute refresh, integrates ACLs, lockd, page I/O, commit, localio probing, and server creation hooks.

## Important APIs/Data Structures
- `nfs3_rpc_wrapper()` wraps synchronous RPC calls and retries `-EJUKEBOX`.
- `nfs3_async_handle_jukebox()` restarts delayed async RPCs and increments `NFSIOS_DELAY`.
- `struct nfs3_createdata` packages create/mkdir/symlink/mknod arguments and results.
- Procedure stubs include getattr, setattr, lookup, access, readlink, create, remove, link, symlink, mkdir, rmdir, readdir, mknod, statfs, fsinfo, pathconf, read/write/commit callbacks, and NLM lock handling.
- `nfs_v3_clientops` exports all operations to the generic NFS client.

## Control Flow
Most stubs allocate result fattrs when needed, build `rpc_message` structures targeting `nfs3_procedures[]`, call synchronously, then refresh or post-update inode attributes. Create-style operations share `nfs3_createdata`, apply POSIX ACL creation, perform the RPC, handle aliases, and then set ACLs. Page I/O setup selects READ/WRITE procedure entries; completion handles jukebox delays, updates inode/writeback state, and optionally probes localio. Commit completion refreshes attributes. Lock close paths coordinate NLM unlocks with NFS I/O counters.

## Dependencies
The file depends on SunRPC, Linux VFS inode/dentry APIs, lockd/NLM, NFS page and writeback structures, ACL helpers, iostat helpers, `internal.h`, `nfs3_fs.h`, and NFSv3 XDR procedure tables from `nfs3xdr.c`.

## Integration Points
`nfs3super.c` registers `nfs_v3_clientops`. `nfs3client.c` supplies create/clone server hooks. `nfs3acl.c` supplies ACL hooks. `namespace.c` supplies submount support. `localio.c` is probed through `nfs_server_is_local()`/`nfs_local_probe_async()` when enabled.

## Risks
RPC retry behavior must avoid unbounded waits during fatal signals or task exit. Attribute cache refreshes are required for coherency after nearly every operation. Create fallback from exclusive to guarded/unchecked modes changes semantics on servers without support. ACL errors are partly tolerated. Page I/O callbacks must correctly return `-EAGAIN` for restarted async calls.

## Test/Build Signals
Runtime signals include full NFSv3 filesystem operations, `-EJUKEBOX` retry handling, ACL inheritance, readdir/readdirplus, lock/unlock on close, write commit/verifier handling, localio probe throttling, softreval lookup/getattr timeouts, and submount traversal. Build signals include `nfs_v3_clientops` resolving all hooks and feature-gated ACL/localio sections compiling.
