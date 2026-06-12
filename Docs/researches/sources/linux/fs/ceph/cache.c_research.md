# Research: sources/linux/fs/ceph/cache.c

## Purpose

`cache.c` implements the active CephFS fscache integration when `CONFIG_CEPH_FSCACHE` is enabled. It registers the filesystem volume with fscache, registers per-inode cookies for regular files, and wraps cookie use, update, invalidation, and unregistration.

## Important APIs and Data Structures

- `ceph_fscache_register_fs()` creates an fscache volume using the Ceph cluster fsid and optional `fscache_uniq` mount option.
- `ceph_fscache_unregister_fs()` relinquishes the volume.
- `ceph_fscache_register_inode_cookie()` acquires an inode cookie for new regular files and stores it in `ci->netfs.cache`.
- `ceph_fscache_unregister_inode_cookie()` relinquishes a per-inode cookie.
- `ceph_fscache_use_cookie()` and `ceph_fscache_unuse_cookie()` bracket cache operations and optionally update cookie coherency data.
- `ceph_fscache_update()` refreshes the cookie with `i_version` and current size.
- `ceph_fscache_invalidate()` invalidates cached data, with a direct-I/O-write flag when requested.

## Control Flow

- Filesystem registration builds a stable volume name in the form `ceph,<fsid>[,<uniq>]`, calls `fscache_acquire_volume()`, reports mount-context errors with `errorfc()`, and stores `NULL` on unsupported/error cases.
- Inode cookie registration exits early when the filesystem has no fscache volume, the inode is not regular, or the inode is not newly instantiated. For valid new regular inodes, it acquires a cookie keyed by `ci->i_vino`, cohered by `ci->i_version`, and sized by `i_size_read(inode)`.
- Successful inode cookie acquisition calls `mapping_set_release_always()` so release callbacks occur even when the folio would otherwise not need them.
- Cookie use/unuse is explicit. `ceph_fscache_unuse_cookie(update=true)` passes current inode version and size back to fscache; the non-update form passes `NULL` coherency data.
- Invalidation passes the current version and size plus `FSCACHE_INVAL_DIO_WRITE` for direct-I/O write invalidations.

## Dependencies

- Depends on Linux fscache APIs: `fscache_acquire_volume`, `fscache_relinquish_volume`, `fscache_acquire_cookie`, `fscache_relinquish_cookie`, `fscache_use_cookie`, `fscache_unuse_cookie`, `fscache_update_cookie`, and `fscache_invalidate`.
- Depends on Ceph inode/client helpers from `super.h` and the inline `ceph_fscache_cookie()` helper declared in `cache.h`.
- Uses inode state and VFS metadata such as `I_NEW`, `S_ISREG`, `i_mapping`, `i_version`, and `i_size`.

## Integration Points

- Called from Ceph mount/unmount paths to register/unregister a cache volume.
- Called from inode lifecycle paths to attach/release per-inode cookies.
- Called by `addr.c` read/writeback and invalidation paths through helpers declared in `cache.h`.
- Shares cookie storage with the netfs inode wrapper at `ci->netfs.cache`.

## Risks

- Cookie acquisition is intentionally limited to new regular inodes; registering later or for non-regular files could create coherency and lifecycle mismatches.
- Coherency depends on correctly updating `i_version` and size during unuse/update/invalidate.
- Failure to call use/unuse around modifying operations can lead to fscache state inconsistencies.
- Volume name construction must remain stable and unique across mounts that use different cache namespaces.

## Test/Build Signals

- Build with `CONFIG_CEPH_FSCACHE=y` to compile this implementation; without it, `cache.h` provides no-op inline substitutes.
- Runtime signals include mounting with fscache enabled, regular-file read/write caching, direct-I/O invalidation, inode eviction, remount/unmount, and mount failure paths when fscache is unavailable.
