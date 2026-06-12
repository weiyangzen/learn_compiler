# Research: sources/linux/drivers/net/wireguard/ratelimiter.c

## Purpose
This file implements WireGuard's handshake ratelimiter, limiting expensive unauthenticated handshake processing per source IP and namespace.

## Important APIs/Data Structures
- `wg_ratelimiter_allow()` checks and updates token buckets for incoming handshake packets.
- `wg_ratelimiter_init()` initializes global table/key/cache state with reference counting.
- `wg_ratelimiter_uninit()` drops a user and tears down global state when the last user exits.
- `struct ratelimiter_entry` stores source address, namespace, token state, timestamp, hash node, and RCU lifetime.
- `gc_work` periodically removes stale entries.

## Control Flow
Initialization creates the entry slab, randomizes a siphash key, initializes table locks, and schedules deferrable GC. Each packet lookup hashes source IP plus net namespace, refills tokens based on elapsed time, and allows or rejects based on available tokens. GC walks buckets and removes expired entries. Uninit cancels GC and frees all entries when the usage count reaches zero.

## Dependencies
It depends on SKB/network namespace addressing, siphash, hashtables, spinlocks, mutexes, RCU, slab cache, jiffies/time helpers, and WireGuard message rate constants.

## Integration Points
- Receive handshake processing uses `wg_ratelimiter_allow()` before expensive cryptographic work.
- `device.c` initializes/uninitializes the ratelimiter for device lifecycle.
- DEBUG module init calls the selftest declared in the header and implemented under `selftest/ratelimiter.c`.

## Risks
- Global init reference counting must match per-device usage or the table can be freed while active.
- Source address parsing must distinguish IPv4 and IPv6 correctly.
- Token refill arithmetic and GC expiration must avoid wraparound errors.
- Locking must allow packet-path use without excessive contention.

## Test/Build Signals
- DEBUG builds can run `wg_ratelimiter_selftest()`.
- Runtime signals are handshake flood resistance, allowed burst behavior, namespace isolation, and clean module/device teardown.
