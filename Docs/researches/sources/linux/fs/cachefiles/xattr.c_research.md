# Research: sources/linux/fs/cachefiles/xattr.c

## Purpose
`xattr.c` stores and validates CacheFiles coherency metadata in backing filesystem extended attributes. It records object size, object content state, netfs auxiliary data, and volume coherency data under the `user.CacheFiles.cache` xattr.

## Important APIs and Data Structures
`struct cachefiles_xattr` stores object size, zero point, object type, content enum value, and cookie auxiliary data. `struct cachefiles_vol_xattr` stores a reserved field and volume coherency payload. The xattr name is `cachefiles_xattr_cache`.

Public functions are `cachefiles_set_object_xattr()`, `cachefiles_check_auxdata()`, `cachefiles_remove_object_xattr()`, `cachefiles_prepare_to_write()`, `cachefiles_set_volume_xattr()`, and `cachefiles_check_volume_xattr()`.

## Control Flow
Object xattr setting allocates a packed buffer, fills object size and content state, copies FS-Cache auxiliary data, obtains write access to the file mount, and calls `vfs_setxattr()`. Content is marked dirty if the cookie has local writes.

Object coherency check reads the exact expected xattr size, verifies object type, auxiliary data, object size, and dirty state. Mismatches return `-ESTALE` so lookup can replace the object.

Removal deletes the xattr, treating already-missing xattrs as success. `cachefiles_prepare_to_write()` writes an xattr marker before local writes unless the object is still a tmpfile.

Volume xattr functions mirror the object path but compare volume coherency data and a reserved field.

## Dependencies
The file depends on VFS xattr APIs, mount write accounting, FS-Cache cookie auxiliary/coherency data, CacheFiles error injection, and trace events. The backing filesystem must support user xattrs.

## Integration Points
`cache.c` requires xattr support during bind. `namei.c` checks object xattrs during open and sets xattrs on new volumes. `interface.c` commits object xattrs on withdrawal and invalidation. `volume.c` sets and checks volume xattrs.

## Risks
The xattr format is persistent on disk, so incompatible changes can make existing caches stale. Dirty content currently logs a warning and treats the object as stale. Failed xattr write can mark the cache dead for non-memory errors. Exact-length reads mean auxiliary length changes invalidate prior objects.

## Test and Build Signals
Signals include successful set/get/remove xattr operations on the backing filesystem, stale-object replacement when auxiliary data or object size changes, volume coherency rejection and burial, and correct behavior when xattrs are missing or fault injection returns `-EIO` or `-ENOSPC`.
