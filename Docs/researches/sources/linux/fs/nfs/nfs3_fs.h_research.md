# Research: sources/linux/fs/nfs/nfs3_fs.h

## Purpose
`nfs3_fs.h` declares NFSv3-specific filesystem hooks used by the NFSv3 client implementation. It bridges ACL support, server creation/cloning, and NFSv3 module registration.

## Important APIs/Data Structures
- Under `CONFIG_NFS_V3_ACL`, it declares `nfs3_get_acl()`, `nfs3_set_acl()`, `nfs3_proc_setacls()`, and `nfs3_listxattr()`.
- Without ACL support, `nfs3_proc_setacls()` is an inline success stub and `nfs3_listxattr` is `NULL`.
- It declares `nfs3_create_server()` and `nfs3_clone_server()` from `nfs3client.c`.
- It declares exported `struct nfs_subversion nfs_v3` from `nfs3super.c`.

## Control Flow
The header itself is declarative. Compile-time ACL configuration determines whether NFSv3 inode operations can expose ACL/xattr behavior or compile to no-op hooks.

## Dependencies
It relies on core NFS types such as `struct inode`, `struct dentry`, `struct nfs_server`, `struct nfs_fh`, `struct nfs_fattr`, `struct nfs_subversion`, and `rpc_authflavor_t` being visible to consumers.

## Integration Points
`nfs3proc.c` includes this header to wire ACL hooks into inode operations and use `nfs3_proc_setacls()` after create/mkdir/mknod. `nfs3client.c` implements server creation hooks. `nfs3super.c` provides `nfs_v3` for pNFS data-server setup and version registration.

## Risks
The no-ACL stub intentionally returns success, so callers must not infer that ACLs were applied when the feature is disabled. Conditional prototypes must stay synchronized with `nfs3acl.c` and inode operation assignments.

## Test/Build Signals
Build signals include NFSv3 compilation with and without `CONFIG_NFS_V3_ACL`. Runtime signals include xattr/ACL operations only appearing when ACL support is enabled and create paths succeeding in both ACL and non-ACL configurations.
