# Research: sources/linux/security/selinux/netnode.c

## Purpose

This file implements a fast cache from IPv4/IPv6 network node addresses to SELinux node SIDs. Node labeling lives in policy, but packet paths need an RCU-friendly cache for repeated lookups.

## Important APIs/Data Structures

- `struct sel_netnode_bkt` stores a bucket list and bounded size.
- `struct sel_netnode` stores `netnode_security_struct`, list node, and RCU head.
- `sel_netnode_hash[256]` is a combined IPv4/IPv6 cache with a per-bucket limit of 16 entries.
- `sel_netnode_sid()` is the public lookup function.
- `sel_netnode_flush()` clears all buckets.
- `sel_netnode_init()` initializes the cache when SELinux is enabled at boot.

## Control Flow

`sel_netnode_sid()` performs a lockless RCU lookup first. On a miss, `sel_netnode_sid_slow()` locks the cache, checks again, allocates an optional cache node, calls `security_node_sid()` with address family and address length, and inserts the result. Insertions add to the bucket head and evict the tail when the bucket is full. Flush walks each bucket safely, deletes nodes with RCU freeing, and resets bucket size.

## Dependencies

The file depends on IPv4/IPv6 address types and helpers, RCU lists, spinlocks, `security_node_sid()` through included SELinux object/security declarations, and `selinux_enabled_boot`.

## Integration Points

SELinux network packet hooks use this cache when computing node labels. Policy reload/cache invalidation paths call `sel_netnode_flush()`.

## Risks

Unsupported address families hit `BUG()`, so callers must pass only `PF_INET` or `PF_INET6`. IPv6 hashing only uses the least significant 32 bits for speed; workloads with many colliding addresses can churn the bounded bucket cache. Allocation failure degrades performance but not correctness because the policy lookup result is still returned.

## Test/Build Signals

Build signals include IPv6-enabled and IPv4-only networking configurations. Runtime signals include correct SID lookup for both families, bucket eviction under repeated unique addresses, clean flush after policy reload, and no RCU lifetime warnings under concurrent packet lookup.
