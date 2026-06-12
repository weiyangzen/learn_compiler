# Research: sources/linux/fs/netfs/internal.h

## Purpose
`internal.h` is the private umbrella header for the netfs support library and embedded FS-Cache frontend. It centralizes cross-file prototypes, configuration-dependent stat/proc helpers, inline synchronization helpers, cache/cookie/volume private APIs, debug macros, and assertions.

## Important APIs/Data Structures
- Declares netfs request/subrequest allocation, collection, retry, write issue, wait, iterator, and stats APIs.
- Declares FS-Cache private cache, cookie, main, proc, stats, and volume APIs.
- Provides inline helpers for proc request list updates, cache-enabled checks, netfs group refcounting, request flag wakeups, acquire-ordered in-progress checks, cache state accessors, and stat increments.
- Exposes global pools, locks, proc lists, debug flags, and numerous atomic counters behind config guards.

## Control Flow
There is no standalone runtime loop, but many inline helpers impose ordering. `netfs_wake_rreq_flag()` clears a request flag with release semantics and wakes waiters. `netfs_check_rreq_in_progress()` and `netfs_check_subreq_in_progress()` use acquire reads so collectors observe completed writes after in-progress flags clear. Cache state helpers use acquire/release loads/stores. Config guards replace proc/stats/FS-Cache behavior with stubs when disabled.

## Dependencies
Includes slab, seq_file, folio_queue, netfs, fscache, fscache-cache, and netfs/fscache trace events. It depends on public struct definitions from `<linux/netfs.h>` and `<linux/fscache*.h>` and on implementation files matching the declared prototypes.

## Integration Points
Every listed netfs implementation file includes this header. It is the boundary between read, write, object lifetime, rolling-buffer, locking, stats, and FS-Cache code. Public netfs files rely on it to keep internal APIs private to `fs/netfs`.

## Risks
Because it centralizes many private contracts, prototype drift here can break multiple translation units. Memory-ordering helpers are subtle and tied to collector/waiter correctness. The always-enabled assertion block can call `BUG()` if invariants fail, which is severe in kernel runtime. Large conditional surfaces mean behavior differs significantly with `CONFIG_PROC_FS`, `CONFIG_NETFS_STATS`, `CONFIG_FSCACHE`, and `CONFIG_FSCACHE_STATS`.

## Test/Build Signals
Build failures in any netfs/FS-Cache object often surface as missing declarations here. Runtime signals include correct proc request list tracking, trace ordering, stat output presence/absence under config options, and lack of stuck waits on `NETFS_RREQ_IN_PROGRESS` or `NETFS_SREQ_IN_PROGRESS`.
