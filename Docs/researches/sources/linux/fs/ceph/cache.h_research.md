# Research: sources/linux/fs/ceph/cache.h

## Purpose

`cache.h` declares the CephFS fscache interface and provides compile-time alternatives for `CONFIG_CEPH_FSCACHE` and non-fscache builds. It lets the rest of CephFS call one stable set of helpers while either routing to fscache/netfs or falling back to ordinary filemap behavior.

## Important APIs and Data Structures

- With `CONFIG_CEPH_FSCACHE`, it declares filesystem and inode registration helpers, cookie use/unuse helpers, update and invalidate helpers, and inline helpers for cookie lookup, resize, writeback unpinning, dirty-folio handling, and cache-enabled checks.
- Without `CONFIG_CEPH_FSCACHE`, the same helper names are defined as no-ops or safe defaults.
- `ceph_fscache_cookie(ci)` returns `netfs_i_cookie(&ci->netfs)` when enabled and `NULL` otherwise.
- `ceph_fscache_dirty_folio` maps to `netfs_dirty_folio` when enabled and `filemap_dirty_folio` otherwise.

## Control Flow

- Callers do not branch on fscache support directly; they call the Ceph wrapper.
- `ceph_fscache_resize()` checks for a valid cookie, uses it with `will_modify=true`, resizes via `fscache_resize_cookie()`, and unuses it with coherency update enabled.
- `ceph_fscache_unpin_writeback()` delegates to `netfs_unpin_writeback()` when fscache exists and returns success otherwise.
- `ceph_is_cache_enabled()` checks `fscache_cookie_enabled()` when supported and returns `false` in no-fscache builds.

## Dependencies

- Includes `linux/netfs.h` always and `linux/fscache.h` only under `CONFIG_CEPH_FSCACHE`.
- Depends on Ceph inode layout through `ceph_inode(inode)` and `struct ceph_inode_info::netfs`.
- The declarations correspond to implementations in `cache.c` for fscache builds.

## Integration Points

- Used by `addr.c` to select dirty-folio behavior, write data into cache, invalidate cache, test whether cache is enabled, and unpin netfs writeback.
- Used by inode and mount lifecycle code outside this file set through the declared registration/unregistration APIs.
- Provides the fscache compatibility layer for any CephFS source that should compile cleanly with and without fscache.

## Risks

- The enabled and disabled branches must preserve compatible semantics. For example, dirty-folio handling must still mark folios dirty in non-fscache builds.
- No-op fallback helpers can hide missing cache invalidations during testing if only non-fscache builds are exercised.
- `ceph_fscache_resize()` performs use/resize/unuse inline; callers must not already hold incompatible fscache state.

## Test/Build Signals

- Compile both `CONFIG_CEPH_FSCACHE=y` and `CONFIG_CEPH_FSCACHE=n` variants.
- In enabled builds, exercise cookie registration, writeback, invalidation, resize, and unpin paths.
- In disabled builds, verify buffered I/O still dirties and writes pages through `filemap_dirty_folio` without unresolved fscache symbols.
