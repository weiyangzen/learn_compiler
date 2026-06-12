# Research: sources/linux/include/net/dst_cache.h

## Purpose
`dst_cache.h` defines a per-CPU destination cache used by tunnels and other paths that repeatedly transmit to the same route.

## Important APIs/data structures
The key structure is `struct dst_cache` with a per-CPU cache pointer and reset timestamp. APIs include `dst_cache_get`, `dst_cache_get_ip4`, `dst_cache_set_ip4`, optional IPv6 `dst_cache_get_ip6`/`dst_cache_set_ip6`, `dst_cache_reset`, `dst_cache_reset_now`, `dst_cache_init`, and `dst_cache_destroy`.

## Control flow
Callers initialize the cache, look up per-CPU cached dst entries with local BH disabled, set IPv4/IPv6 dst plus source address after route lookup, lazily invalidate with `dst_cache_reset`, immediately free with `dst_cache_reset_now` when no users can race, and destroy storage when unused.

## Dependencies
It depends on jiffies, `dst.h`, per-CPU storage, rtable, and optional IPv6 FIB/address types under `CONFIG_IPV6`.

## Integration points
The cache integrates with IP tunnel metadata and transmit paths that need fast repeated route reuse plus cached source address recovery.

## Risks
Local BH must be disabled for get/set operations. `dst_cache_reset_now` requires no concurrent users. Lazy reset leaves old dsts to be freed on later per-CPU lookup, which callers must understand.

## Test/build signals
Build signals include `CONFIG_DST_CACHE` users and IPv6 enabled/disabled builds. Runtime tests should cover per-CPU get/set, reset behavior, source address recovery, and tunnel route changes.
