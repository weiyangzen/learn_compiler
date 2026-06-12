# Research: sources/linux/net/sunrpc/cache.c

## Purpose
This file provides the generic cache framework used by SunRPC authentication and identity-mapping caches. It implements lookup/update, expiry and flushing, userspace upcall/downcall channels, deferred request revisit, seq-file content views, procfs/pipefs registration, and cache unhash/purge operations.

## Important APIs/Data Structures
- `struct cache_detail` is the cache descriptor supplied by individual cache users; it provides hash table sizing, match/init/update/alloc callbacks, parser/show hooks, and queue state.
- `struct cache_head` is the common entry header with flags, expiry, refresh time, refcount, and RCU hlist node.
- Exported cache operations include `sunrpc_cache_lookup_rcu()`, `sunrpc_cache_update()`, `cache_check_rcu()`, `cache_check()`, `cache_flush()`, `cache_purge()`, `sunrpc_init_cache_detail()`, and `sunrpc_destroy_cache_detail()`.
- Userspace channel helpers include `sunrpc_cache_pipe_upcall()`, `sunrpc_cache_pipe_upcall_timeout()`, `qword_add()`, `qword_addhex()`, and `qword_get()`.
- Registration APIs include `cache_register_net()`, `cache_unregister_net()`, `cache_create_net()`, `cache_destroy_net()`, `sunrpc_cache_register_pipefs()`, and `sunrpc_cache_unregister_pipefs()`.
- Deferral state uses `struct cache_deferred_req`, `cache_defer_hash`, and `cache_defer_list`.

## Control Flow
- Lookup first searches an RCU-protected hash bucket for a matching valid, non-expired entry; if not found, it allocates and inserts a new pending entry.
- Update either fills an existing invalid entry directly or inserts a replacement entry while expiring the old one.
- `cache_check_rcu()` determines whether an entry is usable, negative, pending, stale enough to refresh, or needs a userspace upcall and request deferral.
- Upcalls set `CACHE_PENDING`, queue a `struct cache_request`, wake readers on `/proc/net/rpc/<cache>/channel` or pipefs, and userspace writes back through the cache's `cache_parse` callback.
- When an entry becomes fresh, pending deferred requests are revisited and completed channel requests are dequeued.
- A delayed cleaner walks registered caches and removes expired or flushed entries based on `expiry_time`, `last_refresh`, `flush_time`, and `nextcheck`.
- Procfs and pipefs file operations share common `cache_read`, `cache_write`, `cache_poll`, `cache_ioctl`, content seq-file, and flush implementations.

## Dependencies
- Uses RCU, spinlocks, waitqueues, delayed work, seq_file, procfs, pipefs, and kernel user-copy APIs.
- Depends on `netns.h` for per-network `/proc/net/rpc` roots.
- Integrates with fault injection through `fail.h` when `CONFIG_FAIL_SUNRPC` is enabled.
- Tracepoints from `<trace/events/sunrpc.h>` report cache entry updates, expiry, upcalls, and missing listeners.

## Integration Points
- Server GSS caches in `svcauth_gss.c`, UNIX gid maps, IP maps, and other SunRPC auth caches instantiate this framework with cache-specific parse/show/match logic.
- User-space daemons such as rpc.gssd, idmapd, or export/auth helpers consume channel reads and provide downcalls.
- Service request handling can defer an RPC until a cache item becomes valid, then `revisit` the serialized deferred request.
- Pipefs registration exposes the same cache interface under rpc_pipefs for clients that do not use procfs.

## Risks
- Cache entry lifetime combines RCU, cache refs, queue refs, deferred refs, and module refs; mistakes can cause use-after-free or leaked pending entries.
- Missing userspace listeners can turn pending entries into negative entries via timeout paths, changing authorization behavior.
- `qword_get()` and qword escaping are a shared text protocol; parser changes can break user-space daemon compatibility.
- The deferred request limit discards random old/new requests when over capacity, so overload behavior can be non-deterministic.
- Flush semantics intentionally ignore the user-provided timestamp and flush everything to avoid races; callers expecting selective flushes would be wrong.
- Fault injection can force immediate deferral, so tests need to account for alternate timing.

## Test/Build Signals
- Build coverage includes procfs and pipefs variants, plus configurations with `CONFIG_FAIL_SUNRPC`.
- Runtime tests should cover lookup/update, negative entries, expiry, flush, no-listener handling, channel read/write, partial channel reads, FIONREAD, and deferred request revisit.
- Tracepoints and `/proc/net/rpc/<cache>/content` output are key diagnostics.
- Stress tests should include concurrent lookup/update/purge and userspace daemon restart during pending upcalls.
