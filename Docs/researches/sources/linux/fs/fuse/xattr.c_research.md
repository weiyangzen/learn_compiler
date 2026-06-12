# Research: sources/linux/fs/fuse/xattr.c

## Purpose
Implements FUSE extended attribute operations and exposes a generic VFS xattr handler for get, set, list, and remove.

## Important APIs and Data Structures
- `fuse_setxattr()`, `fuse_getxattr()`, `fuse_listxattr()`, and `fuse_removexattr()` send the corresponding FUSE protocol requests.
- `fuse_verify_xattr_list()` validates returned list buffers as NUL-separated non-empty names.
- `fuse_xattr_handler` and `fuse_xattr_handlers[]` register a catch-all xattr namespace handler with the VFS.
- `struct fuse_setxattr_in`, `struct fuse_getxattr_in`, and `struct fuse_getxattr_out` carry protocol arguments.

## Control Flow
Set builds `FUSE_SETXATTR` with name and value payloads, using the negotiated extended setxattr input size when available, maps `-ENOSYS` to `-EOPNOTSUPP`, caches the no-support flag, and updates ctime on success. Get sends `FUSE_GETXATTR`; with size zero it requests only the attribute size, otherwise it copies variable output into the caller buffer.

List follows the same size-query versus data-return pattern for `FUSE_LISTXATTR`, additionally checking inode health and process permission. Non-empty list replies are validated before being returned. Remove sends `FUSE_REMOVEXATTR`, caches unsupported status on `-ENOSYS`, and updates ctime on success. The VFS handler maps a NULL value in set to remove.

## Dependencies
Depends on FUSE request helpers and connection capability flags, Linux xattr limits, and POSIX ACL xattr definitions. Permission checks use FUSE connection policy helpers.

## Integration Points
This file connects VFS xattr operations to the FUSE userspace server protocol. The exported handler array is consumed by FUSE inode/superblock setup so arbitrary xattr namespaces can be forwarded to userspace.

## Risks
Unsupported-operation caching is per connection and changes future behavior after the first `-ENOSYS`. List validation catches malformed server replies but returns `-EIO` rather than partial data. Size query results are capped to `XATTR_SIZE_MAX` or `XATTR_LIST_MAX`; callers still must handle later size races.

## Test and Build Signals
Runtime signals include successful `getfattr`/`setfattr`/list/remove behavior, `-EOPNOTSUPP` after a server returns `-ENOSYS`, ctime changes after successful set/remove, and `-EIO` for malformed list buffers. Build signals include xattr handler API compatibility and FUSE protocol structure definitions.
