# Research: sources/linux/fs/nfs/getroot.c

## Purpose
`getroot.c` obtains and installs the root dentry for an NFS mount from the mount root filehandle. It performs the initial root GETATTR, turns the returned filehandle/attributes into an inode, creates or reuses root dentries, applies security mount options, and handles clone-mount security inheritance.

## Important APIs/data structures
The file has two functions:

- `nfs_superblock_set_dummy_root()` creates the superblock's dummy root dentry with `d_make_root()` and removes it from the inode alias list so later dentry splicing cannot make it visible in unsafe ways.
- `nfs_get_root()` is the exported mount-root setup path.

Important structures are `struct fs_context`, `struct nfs_fs_context`, `struct nfs_server`, `struct nfs_fsinfo`, `struct nfs_fattr`, `struct nfs_fh`, `struct inode`, and `struct dentry`.

## Control flow
`nfs_get_root()` copies `fc->source` for possible root dentry `d_fsdata`, allocates an fattr with optional security label storage, and calls the protocol-specific `getroot()` RPC through `server->nfs_client->rpc_ops`. It then calls `nfs_fhget()` to create or find the root inode and ensures `s->s_root` has a dummy root.

The visible mount root is obtained with `d_obtain_root(inode)`. If the dentry is a root dentry with no existing NFS rename marker, the copied source string is attached to `d_fsdata`. The function then applies LSM mount options: cloned mounts inherit from the parent superblock and require the cloned root inode to be a directory, while normal mounts use `security_sb_set_mnt_opts()`. If the LSM does not accept native labels, NFS security-label capability is cleared. Finally, `nfs_setsecurity()` applies the root inode label from the fetched attributes.

Error paths release the root dentry, fattr, and copied name as needed.

## Dependencies
This file depends on Linux VFS dentry/inode APIs, NFS mount context internals, protocol `getroot` operations, NFS inode creation through `nfs_fhget()`, and LSM security hooks for superblock and dentry/inode labeling.

## Integration points
`nfs_get_root()` is called during NFS superblock/tree construction after mount context validation and server setup. It integrates root inode creation with `inode.c` through `nfs_fhget()` and applies mount security state parsed earlier by `fs_context.c`.

## Risks
The dummy root dentry deliberately removes its alias linkage; changing this can reintroduce dcache aliasing problems during later mounted subtrees. Clone mounts must verify the root is a directory before inheriting security options. The function owns a duplicated source string only until it can attach it to `d_fsdata`; error paths must not leak or double-free it. Security-label capability is mutable based on LSM feedback and must remain synchronized with actual mount options.

## Test/build signals
Runtime signals include successful root GETATTR during mount, correct root dentry acquisition, correct behavior for cloned NFS mounts, security mount option acceptance or clear error reporting, and no dcache alias warnings during unmount or later subtree mounts.
