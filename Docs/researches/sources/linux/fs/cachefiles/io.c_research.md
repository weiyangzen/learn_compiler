# Research: sources/linux/fs/cachefiles/io.c

## Purpose
`io.c` implements the netfs cache I/O operations for CacheFiles. It performs direct-I/O reads and writes to backing cache files, queries cached occupancy, prepares reads and writes around holes and allocation boundaries, handles async completions, and exposes `cachefiles_begin_operation()` to FS-Cache.

## Important APIs and Data Structures
The local `struct cachefiles_kiocb` wraps a kernel `kiocb`, object reference, file reference, completion callback, invalidation counter, and pending write block accounting. The operation table `cachefiles_netfs_cache_ops` supplies netfs callbacks: `read`, `write`, `issue_write`, `prepare_read`, `prepare_write`, `prepare_write_subreq`, `prepare_ondemand_read`, `query_occupancy`, and `end_operation`.

Public functions include `cachefiles_begin_operation()`, `__cachefiles_write()`, and `__cachefiles_prepare_write()`.

## Control Flow
Reads call `fscache_wait_for_operation()`, optionally seek data with `SEEK_DATA`, zero-fill holes, allocate a `cachefiles_kiocb`, and submit `vfs_iocb_iter_read()` with `IOCB_DIRECT`. Completion validates the cookie invalidation counter and invokes the netfs termination callback.

Writes allocate a `cachefiles_kiocb`, account pending blocks in `cache->b_writing`, submit `vfs_iocb_iter_write()`, and on completion subtract pending blocks and mark the cookie as having data.

Read preparation uses `SEEK_DATA` and `SEEK_HOLE` to decide whether a subrequest reads from cache, downloads from server and copies to cache, fills zeroes, or performs on-demand fetch. Write preparation rounds to page/DIO boundaries, checks free space, and can punch partially allocated regions if space is insufficient.

`cachefiles_begin_operation()` installs the netfs ops and snapshots a file reference into `cres->cache_priv2`.

## Dependencies
The file depends on VFS iter I/O, direct I/O support in the backing filesystem, netfs I/O subrequest APIs, FS-Cache access state, `SEEK_DATA`/`SEEK_HOLE`, fallocate hole punching, CacheFiles credentials, and optional on-demand reads.

## Integration Points
FS-Cache calls `cachefiles_begin_operation()` from `cachefiles_cache_ops`. Netfs read and write paths then call the netfs cache ops defined here. `interface.c` provides object/file lifetime; `cache.c` supplies space checks; `ondemand.c` may satisfy missing reads before retry.

## Risks
Direct I/O alignment is a recurring risk. Misaligned writes are skipped or rejected to avoid fallback buffered I/O. File pointer races are handled by taking references under `object->lock`; missing references lead to `-ENOBUFS`. Invalidation races are detected with `inval_counter`, returning `-ESTALE` for stale read completions. Space accounting must subtract pending writes or culling thresholds become inaccurate.

## Test and Build Signals
Signals include clean netfs read/write tests with cache hits, holes, EOF reads, partial cached regions, invalidations, and low-space behavior. On-demand tests should show read preparation issuing requests and retrying after userspace fills data. Backing filesystems must support `read_iter`, `write_iter`, direct I/O, `llseek`, and fallocate behavior expected by this file.
