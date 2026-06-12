# Research: sources/linux/fs/cachefiles/volume.c

## Purpose
`volume.c` manages CacheFiles volume representations. A volume corresponds to an FS-Cache volume cookie and owns an on-disk volume directory plus 256 fanout subdirectories used to distribute cached object files.

## Important APIs and Data Structures
The main structure is `struct cachefiles_volume`, holding the cache pointer, FS-Cache volume cookie, volume dentry, list link, and `fanout[256]` dentries. Public functions are `cachefiles_acquire_volume()`, `cachefiles_free_volume()`, and `cachefiles_withdraw_volume()`.

## Control Flow
`cachefiles_acquire_volume()` allocates a volume, builds a directory name from the FS-Cache volume key with prefix `I`, and looks up or creates the directory under `cache->store`. If newly created, it writes the volume coherency xattr. If pre-existing, it checks the xattr and buries stale directories before retrying. It then creates or opens all 256 `@xx` fanout directories, installs `vcookie->cache_priv`, pins volume accesses, and adds the volume to the cache list.

Freeing removes the volume from the cache list, drops all fanout directories, drops the volume dentry, clears `vcookie->cache_priv`, and frees memory. Withdraw writes the volume xattr before freeing.

## Dependencies
This file depends on directory helpers from `namei.c`, volume xattr helpers from `xattr.c`, CacheFiles credential override helpers, FS-Cache volume access counters, and trace events.

## Integration Points
`interface.c` exposes `cachefiles_acquire_volume()` and `cachefiles_free_volume()` through `cachefiles_cache_ops`. Object lookup uses the volume fanout array to place files by low byte of cookie hash. Cache withdrawal in `cache.c` walks and withdraws volumes.

## Risks
Volume acquisition is all-or-nothing: a failure while creating fanout directories must drop any dentries already acquired. Stale volume coherency requires burial and retry. The volume list shares `object_list_lock`, so list operations must stay synchronized with cache withdrawal.

## Test and Build Signals
Signals include creation of one volume directory and exactly 256 fanout directories, correct xattr validation after rebind, burial of stale volume directories, no leaked dentries on partial setup failure, and clean removal from `cache->volumes` during volume release or cache withdrawal.
