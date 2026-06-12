# Research: sources/linux/fs/xfs/xfs_xattr.h

## Purpose
This header declares the XFS xattr interface used outside `xfs_xattr.c`. It keeps VFS handler exposure and the shared attr-change wrapper available without exposing the full implementation.

## Important APIs/data structures
The header forward-declares `enum xfs_attr_update`, declares `xfs_attr_change(struct xfs_da_args *args, enum xfs_attr_update op)`, and exports `xfs_xattr_handlers`. `struct xfs_da_args` is supplied by the XFS attribute/da-btree headers included by consumers.

## Control flow
There is no runtime control flow. Consumers call `xfs_attr_change` after preparing an args structure with inode, namespace, name, value, and lengths. VFS inode setup attaches `xfs_xattr_handlers` so generic xattr dispatch reaches XFS get/set handlers.

## Dependencies
The declarations depend on XFS da args and VFS xattr handler types being visible through include order. The header itself avoids including the larger attr and VFS headers directly.

## Integration points
The header is used by XFS inode and VFS integration code that needs to register xattr handlers or perform internal attr updates through the same logging/quota-aware path as user operations.

## Risks
The sparse declaration surface means include-order issues can surface if consumers do not already have `struct xfs_da_args` and `struct xattr_handler` visible. Interface drift with `xfs_xattr.c` would break VFS xattr dispatch at build time.

## Test/build signals
Build signals are successful XFS compilation with xattr handler registration. Functional coverage comes from the `xfs_xattr.c` paths: user/trusted/security set/get/list and ACL invalidation on root-namespace updates.
