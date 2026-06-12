# Research: sources/linux/fs/nfs/nfs.h

## Purpose
`nfs.h` is the exported interface from the generic NFS module to version-specific modules. It defines how NFS subversions register their filesystem, RPC version, operation table, superblock operations, and xattr handlers.

## Important APIs/Data Structures
- `struct nfs_subversion` records module ownership, `file_system_type`, `rpc_version`, `nfs_rpc_ops`, `super_operations`, and xattr handlers.
- `find_nfs_version()` locates a registered version by number.
- `get_nfs_version()` and `put_nfs_version()` manage module/reference lifetime.
- `register_nfs_version()` and `unregister_nfs_version()` add/remove version modules.

## Control Flow
Version modules define a static `struct nfs_subversion`, register it at module init, and unregister at module exit. Mount setup can then resolve a requested protocol version and hold its module while building an NFS server.

## Dependencies
The header depends on VFS filesystem types, SunRPC scheduling types, and NFS XDR/version structures. It does not include implementation details of the registry itself.

## Integration Points
`nfs2super.c` and `nfs3super.c` instantiate and register `nfs_v2` and `nfs_v3`. `namespace.c` stores and reference-counts `ctx->nfs_mod` while cloning submounts. `internal.h` embeds `struct nfs_subversion *nfs_mod` in client initialization and mount contexts.

## Risks
Incorrect registration fields can bind a protocol version to the wrong RPC procedure table or operations table. Lifetime mismatches around `get_nfs_version()`/`put_nfs_version()` can unload version modules while contexts still reference them.

## Test/Build Signals
Build signals include successful linkage of version modules against these symbols. Runtime signals include mounting NFSv2/NFSv3 only after their modules register, automatic module reference retention during active mounts/submounts, and clean unregister on module unload when no references remain.
