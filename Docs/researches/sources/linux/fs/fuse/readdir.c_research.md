# Research: sources/linux/fs/fuse/readdir.c

## Purpose
Implements FUSE directory reading, including `READDIR` versus `READDIRPLUS` selection, validation and emission of returned directory entries, dcache/inode linking for plus entries, and optional page-cache-backed directory entry caching.

## Important APIs and Data Structures
- `fuse_readdir()` is the public entry point used by FUSE directory file operations.
- `fuse_readdir_uncached()` sends `FUSE_READDIR` or `FUSE_READDIRPLUS` requests.
- `parse_dirfile()` and `parse_dirplusfile()` validate protocol records and emit directory entries.
- `fuse_direntplus_link()` populates or refreshes dentries/inodes from `READDIRPLUS` entry payloads.
- `fuse_readdir_cached()`, `fuse_add_dirent_to_cache()`, and `fuse_readdir_cache_end()` manage `FOPEN_CACHE_DIR` directory-entry caching.
- `struct fuse_inode::rdc` stores cache version, position, size, completion state, mtime, and i_version.

## Control Flow
`fuse_readdir()` first rejects bad inodes, then tries the cached path when `FOPEN_CACHE_DIR` is set. Cached reading validates seek position, optionally refreshes mtime at directory start, checks cache completion and freshness against mtime/i_version, locks cache pages, parses cached entries, and falls back to uncached reading if the requested position is not in a valid cache.

Uncached reading chooses `READDIRPLUS` when the connection requires it, when auto mode decides the start of a scan should use it, or when the inode advertises a readdirplus hint. It allocates a buffer bounded by `ctx->count`, one page, and `fc->max_pages`, sends the FUSE read request under `fuse_lock_inode()`, parses results, and finalizes the cache when EOF is reached.

`parse_dirplusfile()` emits only until the caller's dir buffer is full, but it keeps walking remaining plus records to link dentries; failed links trigger forced forgets for returned node ids.

## Dependencies
Depends on FUSE protocol structures, FUSE request helpers, inode attribute versioning, dcache APIs, page cache APIs, highmem mapping helpers, POSIX ACL cache invalidation, and VFS `dir_context`.

## Integration Points
Integrates FUSE directory file operations with the VFS `getdents` path, dcache aliasing, inode lookup/attribute refresh through `fuse_iget()` and `fuse_change_attributes()`, and lookup reference accounting through `nlookup` and `FUSE_FORGET`.

## Risks
Directory entry validation is security-sensitive; zero names, overlong names, slash characters, and truncated records are rejected with `-EIO`. Cache coherency depends on mtime/i_version and cache version checks. `READDIRPLUS` must balance lookup references even for entries not emitted to userspace. There is an apparent duplicated `return PTR_ERR(dentry);` in one error branch, harmless but noisy.

## Test and Build Signals
Runtime signals include correct fallback from cache to uncached reads, stable `ctx->pos` behavior across seeks, `READDIRPLUS` dentries appearing in dcache with fresh attributes, and forced forgets when plus linking fails. Build signals include FUSE dirent size macros, `FOPEN_CACHE_DIR`, and inode version helpers.
