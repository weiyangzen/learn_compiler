# Research: sources/linux/fs/afs/xattr.c

## Purpose
This file exposes AFS and YFS ACL operations through Linux extended attributes. It maps `afs.acl` to AFS3 ACL fetch/store RPCs and `afs.yfs.*` names to YFS opaque ACL metadata, replacing older pioctl-style metadata access with xattr handlers.

## Important APIs/Data Structures
- `afs_xattr_get_acl()` and `afs_xattr_set_acl()` implement the `afs.acl` handler.
- `afs_xattr_get_yfs()` and `afs_xattr_set_yfs()` implement the `afs.yfs.` prefix handler.
- `afs_listxattr()` returns the xattr names visible for an inode.
- `afs_xattr_handlers[]` exports the handler table to the AFS inode/superblock setup.
- `struct afs_acl` holds classic ACL bytes and size.
- `struct yfs_acl` holds opaque YFS ACL response state, including ACL, inherited flag, cleaned count, and volume ACL.

## Control Flow
Classic ACL reads allocate an operation without a key, bind the vnode, issue `afs_fs_fetch_acl`, wait for completion, detach `op->acl`, and copy its bytes to the caller if the supplied buffer is large enough. Classic ACL writes reject `XATTR_CREATE`, allocate/copy an ACL payload into `op->acl`, and run `afs_fs_store_acl` synchronously.

YFS reads decode the suffix after `afs.yfs.` into one of four selectors: `acl`, `acl_inherited`, `acl_num_cleaned`, or `vol_acl`. The selected flags are placed in a `struct yfs_acl`, the operation issues `yfs_fs_fetch_opaque_acl`, and the result is either an opaque ACL blob or a formatted numeric string. `-ENOTSUPP` is translated to `-ENODATA`. YFS writes only accept the `acl` suffix and dispatch `yfs_fs_store_opaque_acl2`.

Both ACL operation families commit returned vnode status on success and free allocated ACL buffers through operation `.put` hooks or explicit cleanup.

## Dependencies
The file depends on AFS operation allocation/execution, vnode status commit helpers, AFS and YFS ACL RPC stubs, Linux xattr handler APIs, slab allocation including flexible arrays, and YFS ACL cleanup helpers.

## Integration Points
The AFS filesystem registers `afs_xattr_handlers[]` so VFS xattr syscalls can call these handlers. Status returned by ACL RPCs feeds normal vnode metadata commit logic. YFS ACL support depends on the selected file server supporting YFS opaque ACL calls; unsupported servers surface as missing xattrs.

## Risks
The setter path must not leak an allocated operation if ACL buffer allocation fails; it returns through `afs_put_operation()`. Buffer-size handling follows xattr conventions but must report `-ERANGE` without partial success. YFS numeric fields are returned without a trailing newline, which may matter to user tooling. The YFS fetch operation intentionally does not free `op->yacl` in its `.put` hook because ownership remains with the caller's stack-managed cleanup.

## Test/Build Signals
Build coverage requires AFS xattr handler declarations and YFS ACL types. Runtime tests should cover `getxattr` size-probe calls, too-small buffers, `setxattr` with `XATTR_CREATE`, unsupported YFS servers, each YFS suffix, and status updates after ACL fetch/store.
