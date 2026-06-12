# Research: sources/linux/fs/orangefs/xattr.c

## Purpose

This file implements OrangeFS extended attribute support. It provides get, set, remove, and list operations by translating Linux xattr calls into OrangeFS upcalls, applying OrangeFS protocol limits, hiding reserved OrangeFS system keys from list output, and maintaining a small per-inode xattr cache.

## Important APIs/Data Structures

- `orangefs_inode_getxattr()` fetches a named xattr, supports size probing, and caches positive and negative results.
- `orangefs_inode_setxattr()` sets a named xattr or removes it when called with zero size and a null value.
- `orangefs_inode_removexattr()` sends a remove request and maps missing-key behavior according to create/replace flags.
- `orangefs_listxattr()` iterates xattr names with OrangeFS tokens and copies visible keys into the caller buffer.
- `orangefs_xattr_handlers[]` exposes a default xattr handler with an empty prefix so full names are passed through.
- `struct orangefs_cached_xattr` entries are stored in a 16-bucket hash selected by `xattr_key()`.

## Control Flow

Getxattr rejects symlinks and oversized names, takes the inode xattr semaphore for reading, checks the cache, and either returns cached data/negative result or sends `ORANGEFS_VFS_OP_GETXATTR`. Missing OrangeFS keys map from `-ENOENT` to `-ENODATA` and may create a negative cache entry. Successful values are length-checked, optionally copied to the caller, zero-padded, and cached.

Setxattr validates value and name limits, converts Linux create/replace flags to OrangeFS flags, delegates null zero-length values to removexattr, takes the xattr semaphore for writing, sends `ORANGEFS_VFS_OP_SETXATTR`, and invalidates any cached entry for the key. Listxattr repeatedly sends `ORANGEFS_VFS_OP_LISTXATTR` with a token until `ORANGEFS_ITERATE_END`, validates returned counts and lengths, filters reserved `system.pvfs2.` keys, and supports a size-probe mode.

## Dependencies

The file depends on `protocol.h`, `orangefs-kernel.h`, `orangefs-bufmap.h`, Linux xattr helpers, POSIX ACL xattr names, and hash-list primitives. It uses OrangeFS request allocation/service/release helpers and per-inode state from `struct orangefs_inode_s`, including `xattr_sem` and `xattr_cache`.

## Integration Points

`super.c` attaches `orangefs_xattr_handlers` to the superblock. `symlink.c` and other inode operation tables use `orangefs_listxattr`. ACL paths can call `orangefs_inode_setxattr()` through shared OrangeFS ACL handling. `orangefs-utils.c` and `super.c` share the same service-operation and cache-timeout model.

## Risks

The cache has simple key hashing and relies on timeouts and explicit invalidation on set/remove. Stale positive cache data can persist until timeout if the server changes xattrs externally. `find_cached_xattr()` contains commented-out expiration cleanup, so expired entries are ignored but not reclaimed there. List probing returns an upper-bound estimate based on returned count times maximum name length, not an exact full-list size. Filtering reserved keys requires correct length handling of concatenated null-terminated key names.

## Test/Build Signals

Build signals include xattr handler registration and availability of OrangeFS protocol xattr request/response members. Runtime signals include `getfattr` size probes and reads, missing-key `ENODATA`, create/replace flag semantics, removal through null zero-length setxattr, hidden `system.pvfs2.` keys in list output, multiple list-token iterations, and cache invalidation after set/remove.
