# Research: sources/linux/fs/nfsd/nfscache.c

## Purpose

This file implements the NFSD duplicate reply cache, also called the DRC. The cache detects retransmitted RPC calls and either suppresses duplicate in-progress work, replays a cached reply, or lets a request execute normally. It is designed around per-network-namespace state in `struct nfsd_net`, with a hash table of buckets, per-bucket red-black trees for key lookup, per-bucket LRU lists for eviction, and a shrinker for memory pressure.

The file also owns DRC slab allocation, cache initialization/shutdown, weak checksum computation for request matching, cache entry update after execution, and a proc/seq stats display function.

## Important APIs/Data Structures

- `struct nfsd_drc_bucket`: bucket-local state containing `struct rb_root rb_head`, `struct list_head lru_head`, and `spinlock_t cache_lock`.
- `drc_slab`: global `kmem_cache` for `struct nfsd_cacherep` objects.
- `nfsd_drc_slab_create()` / `nfsd_drc_slab_free()`: global lifecycle for the cache entry slab.
- `nfsd_reply_cache_init(struct nfsd_net *nn)`: computes cache limits, allocates the bucket table, initializes locks/LRU lists, and registers a shrinker.
- `nfsd_reply_cache_shutdown(struct nfsd_net *nn)`: unregisters/frees the shrinker, drains all buckets, and frees the hash table.
- `nfsd_cache_lookup(struct svc_rqst *rqstp, unsigned int start, unsigned int len, struct nfsd_cacherep **cacherep)`: lookup/insert entry point used before request execution. Returns `RC_DOIT`, `RC_REPLY`, or `RC_DROPIT`.
- `nfsd_cache_update(struct svc_rqst *rqstp, struct nfsd_cacherep *rp, int cachetype, __be32 *statp)`: stores a completed reply status or small reply buffer into a cache entry and marks it done.
- `nfsd_reply_cache_stats_show(struct seq_file *m, void *v)`: emits cache sizing, memory, hit/miss, payload miss, and chain length statistics.
- Helper states and cache types used through `struct nfsd_cacherep`: `RC_UNUSED`, `RC_INPROG`, `RC_DONE`, `RC_NOCACHE`, `RC_REPLSTAT`, and `RC_REPLBUFF`.

## Control Flow

Global slab setup starts with `nfsd_drc_slab_create`. Per-network namespace setup calls `nfsd_reply_cache_init`, which chooses `max_drc_entries` from low memory via `nfsd_cache_size_limit`, derives a power-of-two hash size from `TARGET_BUCKET_SIZE`, allocates `nn->drc_hashtbl`, and registers a shrinker whose `private_data` points back to `struct nfsd_net`.

Lookup starts in `nfsd_cache_lookup`. If thread-local cache type is `RC_NOCACHE`, the function records a no-cache stat and returns `RC_DOIT`. Otherwise it computes a weak checksum over the relevant request XDR header with `nfsd_cache_csum`, preallocates a candidate `struct nfsd_cacherep`, selects a bucket from the RPC XID, and inserts or finds an existing entry with `nfsd_cache_insert`.

On a miss, the new entry becomes `RC_INPROG`, limited pruning removes old entries from the bucket, stats and memory accounting are updated, and the caller receives the entry through `cacherep` with return `RC_DOIT`. On a hit, the unused preallocation is freed. If the existing entry is still `RC_INPROG`, the duplicate call returns `RC_DROPIT`. If it is done, the secure-request bit is checked before replay. `RC_REPLSTAT` replays a single status word; `RC_REPLBUFF` appends a cached reply buffer with `nfsd_cache_append`; both return `RC_REPLY`.

After normal request execution, `nfsd_cache_update` stores the reply into the entry created at lookup time. It rejects missing status pointers, excessive replies larger than 256 bytes, and explicit `RC_NOCACHE` updates by freeing the entry. `RC_REPLSTAT` stores one status word. `RC_REPLBUFF` allocates and copies a bounded reply segment starting at `statp`. The entry is moved to the tail of the bucket LRU, marked secure if the request was secure, assigned its cache type, and transitioned to `RC_DONE`.

Eviction is handled by `nfsd_prune_bucket_locked` and the shrinker. Bucket LRUs are oldest-first. Pruning removes expired entries or entries above the max-entry pressure condition, unlinks them from both the red-black tree and LRU, puts them on a dispose list, and frees them after releasing the bucket lock. `nfsd_reply_cache_shutdown` drains each bucket synchronously.

## Dependencies

The file uses kernel memory allocators (`kmem_cache`, `kmalloc`, `kvzalloc`, `kvfree`), red-black trees, lists, spinlocks, atomics, shrinkers, page access, checksum routines, hash helpers, and network address helpers from SUNRPC. It includes NFSD headers `nfsd.h`, `cache.h`, and `trace.h`.

It relies on `struct nfsd_net` fields such as `drc_hashtbl`, `drc_hashsize`, `maskbits`, `max_drc_entries`, `num_drc_entries`, `counter`, `longest_chain`, and `nfsd_reply_cache_shrinker`. It also depends on `struct svc_rqst` fields such as `rq_xid`, `rq_proc`, `rq_arg`, `rq_res`, `rq_res_stream`, `rq_private`, `rq_flags`, `rq_prot`, and `rq_vers`.

Stats and trace integration uses helpers such as `nfsd_stats_rc_hits_inc`, `nfsd_stats_rc_misses_inc`, `nfsd_stats_rc_nocache_inc`, `nfsd_stats_payload_misses_inc`, `nfsd_stats_drc_mem_usage_add/sub`, `trace_nfsd_drc_mismatch`, and `trace_nfsd_drc_found`.

## Integration Points

- NFS request dispatch calls `nfsd_cache_lookup` before executing cacheable procedures and `nfsd_cache_update` after encoding a completed reply.
- Thread-local request metadata (`struct nfsd_thread_local_info`) supplies `ntli_cachetype`, which determines whether lookup participates in the DRC.
- XDR reply replay appends cached bytes through `rqstp->rq_res_stream`; this must match how the RPC reply header has already been composed by the caller.
- Network namespace setup and teardown call `nfsd_reply_cache_init` and `nfsd_reply_cache_shutdown`.
- Global NFSD module/service lifecycle calls the slab create/free functions.
- Runtime observability comes from seq-file stats and tracepoints.

## Risks

- The cache key combines XID, procedure, peer address/port, protocol, version, argument length, and a weak checksum. The checksum is intentionally only a helper; collision handling relies on the full key comparison including checksum, so weak checksum mismatches are traced as payload misses.
- `nfsd_cache_update` computes reply length from pointer arithmetic between `statp` and the response head buffer. A bad `statp` or unexpected response layout would corrupt length accounting.
- Cached reply buffers are intentionally capped at 256 bytes. Larger cacheable replies are dropped from the cache, which is correct but can reduce duplicate suppression.
- `nfsd_prune_bucket_locked` uses `if (max && ++freed > max)` after unlinking, so a nonzero max can remove one more than the nominal limit. That may be intentional tolerance but is worth noting if eviction behavior changes.
- Per-bucket locking protects tree/LRU state, but memory accounting and entry state transitions must remain ordered so lookup does not observe an entry as done before its replay data is ready.
- Shutdown frees entries with bucket-local operations but no explicit global quiescing appears in this file; callers must ensure no concurrent lookups/updates remain.
- Secure replies are not replayed to insecure retransmits. Changes around `RQ_SECURE` need care to avoid leaking data across transport security levels.

## Test/Build Signals

- Build should cover normal NFSD cache lifecycle and shrinker registration paths.
- Unit or integration tests should replay identical RPC calls and verify `RC_REPLY` for completed cached replies and `RC_DROPIT` while the first call is still `RC_INPROG`.
- Tests should cover `RC_NOCACHE`, `RC_REPLSTAT`, and `RC_REPLBUFF` update paths, including oversized replies and allocation failure behavior where possible.
- Retransmit tests should vary XID, payload checksum, client address/port, protocol, version, and argument length to confirm key comparison behavior.
- Memory-pressure tests should exercise shrinker scan/count and verify LRU pruning reduces `num_drc_entries` and memory accounting.
- Security tests should confirm a reply generated on a secure request is not replayed to a matching insecure request.
- Stats tests should validate seq output labels and counter movement for hits, misses, no-cache requests, payload misses, memory use, and longest chain tracking.
