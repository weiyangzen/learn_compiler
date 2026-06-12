# Research: sources/linux/security/selinux/netport.c

## Purpose

This file implements a fast SELinux cache from protocol/port pairs to port SIDs. It reduces repeated policy lookups for network port labeling.

## Important APIs/Data Structures

- `struct sel_netport_bkt` stores bucket size and list.
- `struct sel_netport` stores `netport_security_struct`, list node, and RCU head.
- `sel_netport_hash[256]` is bounded by `SEL_NETPORT_HASH_BKT_LIMIT` entries per bucket.
- `sel_netport_sid()` is the public lookup API.
- `sel_netport_flush()` removes all cached port labels.
- `sel_netport_init()` initializes buckets when SELinux is enabled.

## Control Flow

`sel_netport_sid()` first searches the hash table under RCU. On miss, `sel_netport_sid_slow()` locks the cache, checks again, calls `security_port_sid(protocol, pnum, sid)`, and optionally inserts a new node. Insertions hash by low port bits and evict the tail when a bucket has reached the limit. Flush safely removes every node and resets bucket sizes.

## Dependencies

The file depends on RCU list primitives, spinlocks, IP protocol/port types, SELinux object-security structures, and the security server's `security_port_sid()`.

## Integration Points

Packet and socket hooks can use this cache when deciding port-based access. Policy reload or cache reset code should call `sel_netport_flush()` so policy changes are visible.

## Risks

The hash uses only the port number, so heavily used ports across different protocols share buckets. Allocation failure skips caching but returns the policy result. Unsupported protocol semantics are delegated to `security_port_sid()`, so this cache must not validate protocols independently.

## Test/Build Signals

Runtime signals include lookup success for TCP/UDP or other policy-supported protocols, cache hits after first lookup, bounded eviction behavior, and clean invalidation after policy reload.
