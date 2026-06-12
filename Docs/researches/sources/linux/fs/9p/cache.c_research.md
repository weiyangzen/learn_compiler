# Research: sources/linux/fs/9p/cache.c

## Purpose
Implements FS-Cache integration for 9P sessions and regular-file inodes.

## Important APIs/data structures
Key APIs are `v9fs_cache_session_get_cookie` and `v9fs_cache_inode_get_cookie`. Data uses `v9fs_session_info->fscache`, `v9fs_inode->netfs.cache`, qid path/version keys, and FS-Cache volume/cookie objects.

## Control flow
Session setup creates a volume name from device name plus cache tag or attach name, replacing slashes with semicolons, and acquires an FS-Cache volume. Inode setup ignores non-regular files and already-cached inodes, then acquires a cookie keyed by qid path and version with the current inode size.

## Dependencies
Depends on FS-Cache, netfs inode embedding, 9P qids, session options, and regular-file VFS state.

## Integration points
Called from session initialization and inode instantiation so netfs read/write paths can cache data when mount options request it.

## Risks
Cache key collisions return `-EBUSY` and disable the cookie after logging. Qid version zero and direct/sync mount modes interact with cache policy in fid mode setup. Cookie lifetime must match inode/session teardown.

## Test/build signals
Built with `CONFIG_9P_FSCACHE`. Runtime signals are acquired FS-Cache volumes/cookies, mapping release behavior, and read-only persistent cache operation.
