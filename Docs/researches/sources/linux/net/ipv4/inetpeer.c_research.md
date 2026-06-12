# Research: sources/linux/net/ipv4/inetpeer.c

## Purpose

`inetpeer.c` stores long-lived per-peer IP information independent of routes. It maintains an RB tree of `struct inet_peer` entries, supports lockless lookup with seqlock retry, creates peers on demand, garbage-collects old unreferenced entries under pressure, provides per-peer ICMP-style token-bucket rate limiting, and invalidates an entire peer tree.

## Important APIs/Data Structures

- Public APIs are `inet_peer_base_init()`, `inet_initpeers()`, `inet_getpeer()`, `inet_putpeer()`, `inet_peer_xrlim_allow()`, and `inetpeer_invalidate_tree()`.
- `struct inet_peer_base` contains the RB root, seqlock, and total peer count.
- `struct inet_peer` includes the immutable peer address, RB node, refcount, last-use time (`dtime`), route metrics, redirect counters, rate-limit token state, and RCU head.
- Global tunables are `inet_peer_threshold`, `inet_peer_minttl`, and `inet_peer_maxttl`; the threshold is initialized to roughly 1 percent of memory bounded between 4096 and 65664 entries.

## Control Flow

- `inet_getpeer()` first attempts a lockless RCU/seqlock lookup. If a matching peer is found and the seqlock did not change, it returns without taking a reference.
- On miss or concurrent modification, `inet_getpeer()` takes the base write seqlock with BH disabled, repeats lookup while collecting up to `PEER_MAX_GC` candidates, allocates/inserts a new peer if needed, and then runs `inet_peer_gc()` on collected candidates.
- `inet_peer_gc()` computes an effective TTL that decreases as total peers approach the threshold. Candidates older than TTL and with refcount exactly one are erased from the RB tree, total is decremented, and memory is freed via RCU.
- `inet_putpeer()` decrements the peer refcount and RCU-frees the entry when it reaches zero.
- `inet_peer_xrlim_allow()` implements a token bucket using `rate_tokens` and `rate_last`, allowing bursts up to `XRLIM_BURST_FACTOR * timeout` and consuming `timeout` tokens per allowed message.
- `inetpeer_invalidate_tree()` erases all nodes, puts each peer, periodically reschedules, and resets total count.

## Dependencies

- Uses kernel RB trees, seqlocks, RCU freeing, refcount helpers, jiffies, per-cache slab allocation, physical memory sizing, secure sequence headers, and address comparison helpers from `net/inetpeer.h`.
- IPv4 fragment reassembly uses peers for max-distance tracking; ICMP and route code use peers for rate limiting and metrics.

## Integration Points

- `ip_fragment.c` calls `inet_getpeer_v4()` during fragment queue initialization when `ipfrag_max_dist` is enabled, then uses peer `rid` to detect fragment streams that jump too far ahead.
- ICMPv4/ICMPv6 rate limiting can use `inet_peer_xrlim_allow()` to share rate state by peer.
- Route/cache metric users store persistent peer metrics in `inet_peer`.
- Network namespace or table teardown calls `inetpeer_invalidate_tree()` to drop all peer state.

## Risks

- `inet_getpeer()` can return a peer without incrementing a refcount in the lockless fast path; callers must be in RCU or otherwise obey the documented lifetime rule.
- Garbage collection uses `refcount_dec_if_one()` to remove only idle entries. Incorrect external references can prevent GC or free live peers.
- Token bucket updates are lockless with `READ_ONCE`/`WRITE_ONCE`, so rate limiting is approximate under contention.
- RB tree selection avoids hash-collision DoS but still depends on correct address comparison and seqlock retry behavior.

## Test/Build Signals

- Build coverage is basic INET plus users from route, ICMP, and fragmentation code.
- Runtime validation includes peer creation under RCU, GC under threshold pressure, full tree invalidation, ICMP rate limiting behavior, and fragment max-distance checks that increment peer `rid`.
- Stress tests should watch for RCU stalls, refcount underflows, peer total drift, and memory growth above threshold.
