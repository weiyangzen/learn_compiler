# Research: sources/linux/include/linux/fscache.h

## Purpose
`fscache.h` exposes the filesystem/network-filesystem side of FS-Cache: volume and cookie acquisition, cache coherency updates, invalidation, and cached read/write operations.

## Important APIs/Data Structures
`struct fscache_volume` represents a cached volume with refcounts, key, coherency data, cache binding, flags, and lookup state. `struct fscache_cookie` represents a cached object with refcounts, active/access counters, cache private pointer, object size, key/aux data, flags, and `enum fscache_cookie_state`. Inline APIs wrap slow paths: `fscache_acquire_volume()`, `fscache_relinquish_volume()`, `fscache_acquire_cookie()`, use/unuse/relinquish/update/resize/invalidate cookie helpers, `fscache_begin_read_operation()`, `fscache_read()`, `fscache_begin_write_operation()`, `fscache_write()`, `fscache_write_to_cache()`, and `fscache_note_page_release()`.

## Control Flow
Netfs code acquires a volume, acquires per-object cookies, marks active use, begins cache operations, performs reads/writes through `netfs_cache_ops`, updates coherency, invalidates on conflicting writes, then unuses and relinquishes cookies.

## Dependencies
It includes `linux/fs.h`, `linux/netfs.h`, and `linux/writeback.h`, and conditionally compiles no-op wrappers when FS-Cache is unavailable.

## Integration Points
Network filesystems, netfs helpers, writeback/page-cache code, and FS-Cache backends share this contract.

## Risks
Callers must tolerate NULL cookies and `-ENOBUFS`. Invalidation counters and local-write flags protect coherency; skipping them can serve stale data.

## Test/Build Signals
Build with and without `CONFIG_FSCACHE`, netfs read/write caching tests, direct-I/O invalidation, cache refusal, and page-release paths validate behavior.
