# Research: sources/linux/fs/hfsplus/xattr.c

## Purpose
This file implements HFS+ extended attribute operations for the VFS xattr layer. It handles namespace dispatch, Finder Info stored in catalog records, on-demand creation of the attributes B-tree, inline attribute get/set/list/delete, and catalog flag maintenance.

## Important APIs and Data Structures
`hfsplus_xattr_handlers[]` registers OS X, user, trusted, and security handlers. Public helpers include `__hfsplus_setxattr()`, `hfsplus_setxattr()`, `__hfsplus_getxattr()`, `hfsplus_getxattr()`, and `hfsplus_listxattr()`. Internal helpers initialize attributes-file header/map nodes, copy list names with `osx.` prefixing for unnamespaced keys, and detect special names such as `HFSPLUS_XATTR_FINDER_INFO_NAME` and `HFSPLUS_XATTR_ACL_NAME`.

## Control Flow
Set operations reject resource-fork inodes, remove attributes when value is NULL, and special-case Finder Info by editing the catalog entry directly. Non-Finder attributes ensure the attributes tree exists, then replace or create an inline attribute according to `XATTR_CREATE` and `XATTR_REPLACE`. Successful set/delete updates catalog `HFSPLUS_XATTR_EXISTS` and `HFSPLUS_ACL_EXISTS` flags and inode ctime. Get operations return Finder Info from catalog records or look up inline attribute records in the attributes B-tree. List operations report nonzero Finder Info and then iterate B-tree records for the inode.

## Dependencies
The implementation depends on HFS+ catalog and attributes B-tree helpers, Unicode conversion, page-cache writes for attributes-file initialization, Linux xattr namespace constants, capability checks for trusted attributes, and HFS+ inode/superblock private state.

## Integration Points
Namespace wrapper files call `hfsplus_getxattr()` and `hfsplus_setxattr()` with their prefix. Security initialization calls `__hfsplus_setxattr()` directly with complete security names. Attribute creation integrates with catalog-tree dirtiness, attributes-file inode allocation, and the generic VFS xattr handler table exposed by the superblock.

## Risks
Only inline attribute records are supported; fork-data and extents attributes return unsupported. The attributes tree creation state machine can leave the filesystem in `FAILED_ATTR_TREE` on non-space errors. Name construction uses fixed HFS+ maximum string buffers, so prefix/name length assumptions must remain consistent with HFS+ limits. Finder Info size must match folder/file record layouts exactly.

## Test and Build Signals
Build coverage requires HFS+ xattr handlers and attributes/catalog helpers. Runtime signals include setting, replacing, listing, and removing user/security/trusted/OSX xattrs; Finder Info get/set for files and directories; trusted xattr listing under `CAP_SYS_ADMIN`; and failure paths for no attributes tree, oversize buffers, unsupported fork-data records, and resource-fork inodes.
