# Research: sources/linux/include/linux/netfilter/nf_conntrack_common.h

## Purpose
`nf_conntrack_common.h` defines common conntrack state shared across netfilter users: statistics, pointer tagging masks, the minimal reference-counted `struct nf_conntrack`, and generic get/put helpers that avoid direct module dependencies.

## Important APIs/Data Structures
- `struct ip_conntrack_stat` contains counters for found entries, invalid packets, insert success/failure, clash resolution, drops, early drops, expectation lifecycle, search restarts, and long chains.
- `NFCT_INFOMASK` and `NFCT_PTRMASK` describe low-bit tagging used where conntrack pointers are combined with small info values.
- `struct nf_conntrack` contains a `refcount_t use` reference count.
- `nf_conntrack_destroy()` is the external destructor called when the last reference is released.
- `nf_conntrack_put()` decrements the reference count and destroys on zero; `nf_conntrack_get()` increments when non-null.

## Control Flow
Consumers hold a pointer to `struct nf_conntrack` or a tagged pointer plus conntrack info. On acquisition they call `nf_conntrack_get()`; on release they call `nf_conntrack_put()`. The put helper checks for null, decrements with `refcount_dec_and_test()`, and calls `nf_conntrack_destroy()` only for the final reference.

## Dependencies
The header depends on `linux/refcount.h` and UAPI conntrack common definitions. It deliberately provides helpers that can be used without depending directly on the full nf_conntrack module internals.

## Integration Points
This file is included by skb conntrack users, netfilter hooks, NAT helpers, protocol helpers, and ctnetlink paths. The pointer masks integrate with skb conntrack metadata that stores an `nf_conntrack` pointer plus `enum ip_conntrack_info` bits.

## Risks
Misusing tagged pointers without applying `NFCT_PTRMASK` can pass invalid addresses to refcount helpers. Double puts and missing gets affect shared conntrack lifetime. Statistics fields are unsigned int and must be updated in the correct per-CPU/global context by implementation code.

## Test/Build Signals
Build conntrack and non-conntrack netfilter consumers. Runtime signals include refcount debugging, module unload with active flows, skb clone/copy conntrack ownership tests, and conntrack statistics changing for insertion, drop, expectation, and clash cases.
