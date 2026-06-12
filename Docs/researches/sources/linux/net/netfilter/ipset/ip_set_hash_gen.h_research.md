# Research: sources/linux/net/netfilter/ipset/ip_set_hash_gen.h

## Purpose
This header is the generic macro template for hash-backed ipset types. It generates family-specific variants, hash table management, add/delete/test/list paths, timeout GC, resizing, and create logic for concrete hash modules.

## Important APIs/Data Structures
- `struct hbucket` stores an RCU-freed bucket array with a bitmap of used slots, `size`, `pos`, and aligned element data.
- `struct htable` stores table size, per-region locks/counters, ref counters for resizing/dumping/GC, and bucket pointers.
- `struct htype` is generated per set type and stores the RCU table pointer, delayed GC state, max elements, jhash seed, bucket size, optional netmask/bitmask/markmask, resize backlog, and optional prefix bookkeeping.
- Generated variant callbacks include add, delete, test, resize, list, head, flush, destroy, uref, GC cancel, and create when `IP_SET_EMIT_CREATE` is defined.

## Control Flow
Add computes a jhash key, locks the bucket region, rejects duplicates unless replacement is allowed, reuses expired/deleted slots, expands buckets, or returns `-EAGAIN` to trigger resize. Delete clears a used slot, destroys extensions, updates prefix bookkeeping, and may shrink or remove a bucket. Test runs under RCU and either checks one key or iterates known CIDR prefixes for network-aware types. Resize allocates a larger table, rehashes live elements, publishes with RCU, replays queued kernel add/delete operations, and retires the old table after readers drain. GC scans one region per delayed-work run and deletes expired elements.

## Dependencies
The template requires concrete type functions for equality, listing, next-range state, and optional network/match flag manipulation. It depends on jhash, RCU, spinlocks, delayed work, ipset extension helpers, nfnetlink lock assertions, and optional netmask/bitmask feature macros.

## Integration Points
`ip_set_hash_ip.c` and `ip_set_hash_ipmac.c` include this header twice for IPv4 and IPv6 variants. The generated create function is exposed as `hash_ip_create` or `hash_ipmac_create` when `IP_SET_EMIT_CREATE` is defined and is referenced from the type registration structure.

## Risks
Concurrency is the dominant risk: resize, dump, GC, and kernel-side updates can overlap. The `uref/ref` counters and resize add/delete backlog must preserve old tables until readers finish. Bucket growth must keep element writes visible before `pos` and `used` updates. Extension cleanup and prefix bookkeeping must run for every overwrite, reuse, expiry, delete, flush, and destroy path.

## Test/Build Signals
Build hash types with IPv4 and IPv6 support, timeout, counters, comments, skbinfo, forceadd, custom bucketsize/initval, netmask, and bitmask. Runtime signals include resize under userspace range adds, concurrent packet add/delete during resize, dump while resizing, timeout GC, full-set errors, duplicate handling, and lockdep/RCU validation.
