# Research: sources/linux/net/netfilter/nf_conntrack_core.c

## Purpose
`nf_conntrack_core.c` is the central connection tracking implementation for netfilter. It parses packet tuples, creates and confirms conntrack entries, performs lockless hash lookups, resolves insertion clashes, expires and destroys entries, coordinates extensions and expectations, exposes generic netlink tuple helpers, and initializes/tears down global and per-net conntrack state.

## Important APIs/Data Structures
Global state includes `nf_conntrack_hash`, `nf_conntrack_htable_size`, `nf_conntrack_max`, `nf_conntrack_locks[]`, `nf_conntrack_expect_lock`, `nf_conntrack_generation`, the `nf_conntrack` slab cache, and delayed GC state in `struct conntrack_gc_work`.

Major exported APIs include tuple parsing and inversion (`nf_ct_get_tuplepr()`, `nf_ct_invert_tuple()`), lookup (`nf_conntrack_find_get()`), insertion (`nf_conntrack_hash_check_insert()`, `__nf_conntrack_confirm()`), allocation/free (`nf_conntrack_alloc()`, `nf_conntrack_free()`), deletion (`nf_ct_delete()`), cleanup iteration, hash allocation/resizing, timeout/status mutation, and packet entry point `nf_conntrack_in()`. The file also publishes `nf_conntrack_hook` callbacks for update, destroy, tuple extraction, skb attach, set-closing, confirm, and ID generation.

## Control Flow
Ingress begins at `nf_conntrack_in()`: it ignores already tracked or untracked skbs, extracts the L4 protocol and offset, gives ICMP errors special related-flow handling, resolves or initializes a normal conntrack with `resolve_normal_ct()`, runs protocol-specific packet validation/state transition, records first reply events, and returns a netfilter verdict.

New flow creation uses `init_conntrack()`: invert the original tuple, choose a zone from any template, allocate an unconfirmed `struct nf_conn`, attach configured extensions, check matching expectations, optionally assign helpers, set the skb-held reference, and return the original tuple hash. Confirmation in `__nf_conntrack_confirm()` recomputes hash buckets under generation-protected double locks, rejects dying or stale-extension entries, checks duplicate original/reply tuples and chain length, inserts both tuple hashes, sets `IPS_CONFIRMED`, validates extension generation again, and queues NEW/RELATED/HELPER events.

Lookup uses RCU nulls lists plus refcount revalidation to handle `SLAB_TYPESAFE_BY_RCU`. Deletion marks `IPS_DYING`, emits destroy events, removes expectations and helper state, unlinks both hashes, and either releases immediately or queues the entry on the ecache dying list for event redelivery. GC scans buckets incrementally, expires old entries, and performs pressure-driven early drop for non-assured or protocol-approved entries.

## Dependencies
The core depends on protocol trackers for TCP, UDP, ICMP/ICMPv6, optional SCTP/GRE, NAT hooks, helper and expectation subsystems, extension infrastructure, event cache, zones, labels, timeout/timestamp/accounting/synproxy extensions, BPF conntrack kfunc registration, net namespaces, RCU/nulls lists, seqcount-protected hash resizing, workqueues, and slab caches.

## Integration Points
This file is the hub for conntrack. Netfilter hooks call `nf_conntrack_in()` and confirmation callbacks. Helpers create expectations that `init_conntrack()` consumes. NAT queries tuple availability and receives cleanup callbacks. Event cache receives NEW/RELATED/REPLY/DESTROY notifications. BPF and ctnetlink use allocation, insertion, tuple serialization, timeout, and status helpers. Net namespace lifecycle calls per-net init and cleanup routines.

## Risks
The highest-risk areas are RCU/refcount correctness with `SLAB_TYPESAFE_BY_RCU`, hash resize generation handling, double-lock ordering, extension generation invalidation, expectation/master lifetime, destroy-event redelivery ownership, NAT clash resolution, and pressure GC. Tuple parsing must reject fragments and malformed headers without crashing. Confirmation must set timeout and hash links before exposing `IPS_CONFIRMED`. The source contains several duplicated lines and visibly unusual brace/comment text in the provided snapshot; these are important build and review signals.

## Test/Build Signals
Build signals include protocol tracker initialization, expectation/helper initialization, BPF kfunc registration, hash-table allocation, and per-net stat allocation. Runtime tests should cover IPv4/IPv6 TCP/UDP/ICMP flows, expected related flows, NAT tuple clashes, hash resize under traffic, namespace teardown, event listener congestion and redelivery, table-full early drop, extension invalidation during helper removal, BPF-created entries, and netlink tuple conversion.
