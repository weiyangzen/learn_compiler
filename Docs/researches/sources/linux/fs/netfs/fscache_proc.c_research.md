# Research: sources/linux/fs/netfs/fscache_proc.c

## Purpose
`fscache_proc.c` installs and removes FS-Cache procfs views under the netfs proc tree. It provides human-readable observability for cache, volume, and cookie state.

## Important APIs/Data Structures
- Provides `fscache_proc_init()` and `fscache_proc_cleanup()`.
- Creates `/proc/fs/fscache` as a symlink to `netfs`.
- Creates seq files `fs/netfs/caches`, `fs/netfs/volumes`, and `fs/netfs/cookies`.
- Uses `fscache_caches_seq_ops`, `fscache_volumes_seq_ops`, and `fscache_cookies_seq_ops`.

## Control Flow
Initialization first creates the compatibility symlink, then creates each seq file. Any failure after the symlink removes the symlink and returns `-ENOMEM`; successful initialization returns zero. Cleanup removes the `fs/fscache` subtree.

## Dependencies
Depends on `CONFIG_PROC_FS` through declarations in `internal.h`, Linux procfs APIs, and seq operations exported by cache, volume, and cookie implementation files.

## Integration Points
Called by `fscache_init()` during netfs initialization. The proc entries expose state maintained by `fscache_cache.c`, `fscache_volume.c`, and `fscache_cookie.c`; tools and developers can inspect live FS-Cache state through the compatibility `/proc/fs/fscache` path or the canonical `/proc/fs/netfs` files.

## Risks
Cleanup removes only `fs/fscache`, while created files live under `fs/netfs`; full netfs cleanup removes the broader subtree. Failure handling removes the symlink but not necessarily any already-created `fs/netfs/*` entries if a later create fails, relying on outer initialization cleanup to remove `fs/netfs`. Proc file creation is optional observability, but initialization failure here prevents FS-Cache startup.

## Test/Build Signals
Build depends on procfs APIs and seq ops being declared. Runtime signals include presence of `/proc/fs/fscache` and `caches`, `volumes`, `cookies` under `/proc/fs/netfs`; initialization failure should unwind without dangling symlink entries.
