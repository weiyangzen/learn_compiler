# Research: sources/linux/fs/netfs/fscache_cache.c

## Purpose

`fscache_cache.c` manages FS-Cache cache-level records. It allocates cache cookies, looks up or creates named and unnamed cache records, transitions cache state from absent to preparing to active or withdrawn, pins active caches during access, handles cache I/O errors, and exposes cache status through procfs when enabled.

## Important APIs/Data Structures

- Global state includes the `fscache_caches` list, exported `fscache_addremove_sem`, exported `fscache_clearance_waiters`, and `fscache_cache_debug_id`.
- Exported APIs are `fscache_acquire_cache()`, `fscache_relinquish_cache()`, `fscache_add_cache()`, `fscache_io_error()`, and `fscache_withdraw_cache()`. `fscache_put_cache()` is externally callable in this file's context but not exported here.
- Internal helpers include `fscache_alloc_cache()`, `fscache_get_cache_maybe()`, and `fscache_lookup_cache()`.
- Core state lives in `struct fscache_cache`: name, refcount, debug ID, cache list link, operations table, private backend data, state, access counter, volume count, and object count.
- Procfs support defines `fscache_caches_seq_ops` for `/proc/fs/fscache/caches`.

## Control Flow

Cache acquisition calls `fscache_lookup_cache()` with a required name. Lookup first scans under the read side of `fscache_addremove_sem`; if no suitable record exists, it allocates a candidate, retries under the write lock, may reuse an unnamed cache record by assigning the candidate name, or appends a new record. `fscache_acquire_cache()` then atomically moves the cache from `FSCACHE_CACHE_IS_NOT_PRESENT` to `FSCACHE_CACHE_IS_PREPARING`, otherwise returns `-EBUSY`.

`fscache_add_cache()` requires the preparing state, pins `n_accesses` to prevent withdrawal wakeups, installs the backend operations and private data under the write lock, transitions to active, and logs the new cache. `fscache_begin_cache_access()` permits users only while active: it checks liveness, increments `n_accesses`, uses a memory barrier, rechecks liveness, and backs out if the cache was withdrawn concurrently. `fscache_end_cache_access()` decrements `n_accesses` and wakes waiters when it reaches zero.

Errors and teardown are state transitions. `fscache_io_error()` moves an active cache to `FSCACHE_CACHE_GOT_IOERROR` and logs. `fscache_withdraw_cache()` marks the cache withdrawn, drops the artificial access pin, and waits for active accesses to drain. `fscache_relinquish_cache()` clears backend pointers, resets state to not-present, and drops the caller reference. Final `fscache_put_cache()` removal deletes the record from the global list and frees its name and memory.

## Dependencies

This file depends on FS-Cache internal state helpers, tracepoints, and cache state enums from `internal.h`. It uses Linux list, rwsem, waitqueue, atomic, refcount, slab/string allocation, procfs seq_file, and export infrastructure. The cache operations table is provided by cache backends such as cachefiles.

## Integration Points

FS-Cache backend modules acquire and add cache records before serving netfs cookies, and withdraw/relinquish them during shutdown or error handling. Netfs and fscache I/O paths call begin/end cache access to pin a live cache while doing cache operations. Procfs code consumes `fscache_caches_seq_ops` to display cache state, refs, volumes, objects, access count, state letter, and name.

## Risks

The lookup path has a named/unnamed cache adoption case; incorrect locking or name transfer could leak names or create duplicate cache records. State and access counter ordering is concurrency-sensitive: withdrawal relies on preventing new access, dropping the artificial pin, and waiting for `n_accesses` to reach zero. `fscache_put_cache()` removes a cache from the global list only on final reference, so missing references can use-after-free and leaked references can keep dead caches visible. Procfs iteration must hold `fscache_addremove_sem` for stable list traversal.

## Test/Build Signals

Build coverage requires `CONFIG_FSCACHE` and optionally `CONFIG_PROC_FS`. Runtime signals include acquiring duplicate cache names returning `-EBUSY`, adding and withdrawing a cache backend, I/O error state transition, access pin/drain behavior during withdrawal, named adoption of an unnamed cache record, final reference freeing, and `/proc/fs/fscache/caches` output when procfs support is enabled. Tracepoints for cache ref and access transitions are key diagnostics.
