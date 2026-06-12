# Research: sources/linux/net/core/dst_cache.c

## Purpose
`dst_cache.c` implements a per-CPU cache for `struct dst_entry` pointers and associated source addresses. It provides fast softirq-context reuse of route destinations while supporting global resets and route validity checks.

## Important APIs/data structures
- `struct dst_cache_pcpu` stores `refresh_ts`, cached `dst`, `local_lock_t bh_lock`, route `cookie`, and either IPv4 or IPv6 source address.
- Public APIs include `dst_cache_get()`, `dst_cache_get_ip4()`, `dst_cache_set_ip4()`, `dst_cache_set_ip6()`, `dst_cache_get_ip6()`, `dst_cache_init()`, `dst_cache_destroy()`, and `dst_cache_reset_now()`.
- Internal helpers `dst_cache_per_cpu_dst_set()` and `dst_cache_per_cpu_get()` manage reference transitions and validity checks.

## Control flow
Set operations lock the current CPU cache slot in BH context, release the old destination, hold the new one, store cookies and source address, and unlock. Get operations lock the current CPU slot, hold the cached destination, then reject it if the cache was reset or if the destination is obsolete and its ops `check()` fails for the stored cookie. On failure the slot is cleared and refresh timestamp updated.

Initialization allocates zeroed per-CPU slots, initializes each local lock, and resets the cache timestamp. Destroy releases cached destinations from every CPU and frees the per-CPU allocation. `dst_cache_reset_now()` updates the reset timestamp and immediately clears all per-CPU cached destinations.

## Dependencies
The file depends on percpu allocation, local locks, `net/dst_cache.h`, IPv4 route helpers, optional IPv6 fib helpers, jiffies, and destination refcount APIs. IPv6-specific APIs are compiled under `CONFIG_IPV6`.

## Integration points
The cache is used by tunneling and metadata destination code to speed route reuse. `dst.c` calls `dst_cache_destroy()` or `dst_cache_reset_now()` for metadata tunnel destinations when appropriate. IPv4 and IPv6 callers can store and retrieve the selected source address along with the route.

## Risks
The helper warns if used outside softirq context for per-CPU operations. Cached destinations hold references, so every replacement and destroy path must release exactly once. Reset timestamp comparisons are lockless through `READ_ONCE()`, and obsolete route checks depend on protocol `dst_ops->check()` correctness.

## Test/build signals
No local tests are listed. Exports are GPL-only. Build varies with `CONFIG_IPV6`; the base cache APIs compile independently of IPv6 support.
