# Research: sources/linux/fs/cachefiles/interface.c

## Purpose
`interface.c` implements the FS-Cache facing operations for CacheFiles. It allocates per-cookie backing objects, looks them up on disk, handles cookie withdrawal and invalidation, resizes backing files, commits metadata, and publishes `cachefiles_cache_ops`.

## Important APIs and Data Structures
The central structure is `struct cachefiles_object`, allocated from `cachefiles_object_jar` and tied to an `fscache_cookie` and `cachefiles_volume`. The exported FS-Cache operation table is `cachefiles_cache_ops`.

Important helpers include `cachefiles_alloc_object()`, `cachefiles_see_object()`, `cachefiles_grab_object()`, `cachefiles_put_object()`, `cachefiles_lookup_cookie()`, `cachefiles_resize_cookie()`, `cachefiles_withdraw_cookie()`, and `cachefiles_invalidate_cookie()`.

## Control Flow
Lookup starts when FS-Cache calls `.lookup_cookie`. CacheFiles allocates an object, initializes optional on-demand state, cooks the key into a filename, overrides credentials, calls `cachefiles_look_up_object()`, links the object into the cache object list, and adjusts the backing file size to a direct-I/O block multiple.

Resize updates cookie object size. Shrinking truncates the backing file to a rounded DIO size and zero-fills padding if necessary. Withdrawal removes the object from active lists, cleans on-demand state, commits xattrs or deletes retired objects, unmarks the inode, closes the file, clears `cookie->cache_priv`, and drops the object reference.

Invalidation swaps the current backing file for a tmpfile, marks the object as no-data and needing update, resumes FS-Cache invalidation, then buries the old file if it was linked.

## Dependencies
The file depends on FS-Cache cookie/volume APIs, netfs cache resources, CacheFiles naming and tmpfile helpers, xattr coherency helpers, VFS truncate/fallocate/change notification, and optional on-demand object initialization.

## Integration Points
`cachefiles_cache_ops` is registered by `cachefiles_add_cache()`. Netfs I/O enters CacheFiles through `.begin_operation`, which points to `cachefiles_begin_operation()` in `io.c`. Object lookup integrates with `key.c` and `namei.c`; coherency integrates with `xattr.c`.

## Risks
Reference-counting and object-list lifetime are critical because FS-Cache may withdraw cookies while operations still hold access references. Invalidation swaps file pointers under `object->lock`, so I/O code must acquire stable file references. Size adjustment must preserve DIO alignment without exposing unintended padding as object data.

## Test and Build Signals
Signals include successful FS-Cache cookie lookup, correct creation or reuse of backing files, xattr updates on withdrawal, object deletion on retired cookies, tmpfile replacement on invalidation, and no object reference leaks under repeated mount, unmount, cache drop, and invalidation tests.
