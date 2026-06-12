# Research: sources/linux/fs/nfsd/filecache.c

## Purpose
`filecache.c` implements NFSD's open file cache. It reuses open `struct file` objects across RPC operations, handles garbage-collected and non-garbage-collected lifetimes, closes cached files on conflicting filesystem events, and exposes cache statistics.

## Important APIs/Data Structures
- `struct nfsd_file` is allocated from `nfsd_file_slab`, keyed by inode pointer in `nfsd_file_rhltable`, and can hold an open file, credentials, net namespace, permissions, fsnotify mark, LRU links, refcount, and direct-I/O alignment attributes.
- `struct nfsd_file_mark` wraps an inode fsnotify mark with an NFSD-specific reference counter.
- `nfsd_file_acquire_gc()`, `nfsd_file_acquire()`, `nfsd_file_acquire_opened()`, `nfsd_file_acquire_local()`, and `nfsd_file_acquire_dir()` all funnel through `nfsd_file_do_acquire()`.
- `nfsd_file_put()`, `nfsd_file_get()`, `nfsd_file_file()`, and `nfsd_file_put_local()` are the reference and access APIs.
- Cache lifecycle is controlled by `nfsd_file_cache_init()`, `nfsd_file_cache_start_net()`, `nfsd_file_cache_purge()`, `nfsd_file_cache_shutdown_net()`, and `nfsd_file_cache_shutdown()`.
- Eviction uses `list_lru`, a shrinker, delayed laundrette work, and per-net `struct nfsd_fcache_disposal` queues.

## Control Flow
Acquisition verifies the filehandle, looks for an existing matching object by inode, net namespace, current credentials, permission mask, and GC mode, and waits if a matching object is still under construction. If none exists, it allocates a pending object, inserts it into the rhashtable under inode locking, opens or adopts a file, records direct-I/O attributes, creates fsnotify marks for regular files, then clears the pending bit and returns the object.

GC-backed objects are placed on the LRU after successful construction. `nfsd_file_put()` marks cached objects as referenced/recent and drops references; the laundrette and shrinker walk the LRU, skip objects in writeback or still in use, unhash evictable objects, and move them to per-net disposal lists. NFSD service threads later drain the per-net lists via `nfsd_file_net_dispose()`.

Conflict handling starts from lease notifiers, fsnotify delete/attribute events, explicit close-by-inode calls, or cache purge. These paths unhash matching GC objects and either dispose them synchronously or queue delayed disposal.

## Dependencies
- Kernel rhashtable/rhltable, list LRU, shrinker, RCU, refcount, fsnotify, file lease notifier, slab, page cache, and credentials APIs.
- NFSD VFS/filehandle helpers from `vfs.h`, `nfsd.h`, `nfsfh.h`, `netns.h`, `filecache.h`, and tracepoints.
- Optional localio invalidation via `CONFIG_NFS_LOCALIO`.

## Integration Points
- NFSv3 read/write/commit and general NFSD VFS paths acquire cached files through this module.
- `localio.c` uses `nfsd_file_acquire_local()` and `nfsd_file_put_local()` for local client bypass.
- Rename/unlink paths can call `nfsd_file_close_inode_sync()` to avoid reexport side effects from held-open files.
- Per-net `nfsd_net::fcache_disposal` stores delayed close work for service threads.

## Risks
- The core race surface is construction of shared objects: pending bits, rhashtable insertion, inode lock, refcounts, and wakeups must remain aligned.
- `nf_inode` is intentionally not dereferenced because the object does not own an inode reference; it is only a hash key.
- FS notify and lease callbacks can force close while RPC workers are acquiring or using files.
- Writeback errors reset the NFS write verifier on close or reuse; missing this would break client cache consistency.
- Localio acquisition intentionally bypasses connection-based authorization, so callers must supply correct local credentials and auth domains.

## Test/Build Signals
- Build coverage should include NFSD with and without `CONFIG_NFS_LOCALIO`.
- Runtime indicators include filecache stats (`total inodes`, `lru entries`, hits, acquisitions, evictions, mean age), tracepoints for allocation/open/GC/close, and lack of stuck pending waits.
- Behavioral tests should cover cache hits, stale-open retry, LRU eviction under memory pressure, lease conflicts, unlink/rename closeout, and per-net shutdown purge.
