# Research: sources/linux/include/net/netfilter/nf_conntrack.h

## Purpose
This header defines the central netfilter connection tracking object and public conntrack core APIs. It covers per-net state, tuple hashes, status/lifetime helpers, allocation, confirmation, refresh/kill, garbage collection, accounting hooks, hash table globals, and skb fragment handling.

## Important APIs and Data Structures
Core types include `union nf_conntrack_proto`, `union nf_conntrack_expect_proto`, `struct nf_conntrack_net`, and `struct nf_conn`, which embeds two tuple hashes, status, timeout, possible helper/master linkage, extensions, labels/secmark, NAT/timeout state, and protocol-private data. APIs get tuples and net namespaces, allocate/free conntracks, insert into the hash, test tuple availability, refresh or kill entries with accounting, iterate cleanup, alter replies, check template/confirmed/dying/expired/GC state, resize hash tables, allocate templates, count entries, and trim/defrag skbs.

## Control Flow
Packet processing derives a tuple with `nf_ct_get_tuplepr()`, allocates or finds a conntrack, stores original/reply tuplehashes, updates status and timeout, confirms the entry into the global hash, refreshes timeout/accounting on matching packets, and eventually deletes or garbage-collects expired/dying entries. Extensions provide optional features such as accounting, helper, labels, timestamp, timeout, and NAT-related data.

## Dependencies
It depends on netfilter conntrack tuple/status UAPI, net namespaces, sk_buffs, timers/jiffies, refcounting through `nf_conntrack`, seqcount/spinlock hash generation, per-CPU stats, RCU, and extension headers.

## Integration Points
This is the primary integration point for netfilter hooks, NAT, helpers, expectations, nftables/iptables ct matching, BPF conntrack helpers, protocol trackers, and per-net conntrack sysctls/stats.

## Risks
Conntrack lifetime and concurrency are high risk: tuplehash insertion, confirmation, dying/expired bits, timeout updates, extension pointers, and namespace refs must be synchronized. Hash resizing and iteration cleanup must avoid use-after-free. Tuple manipulation can affect NAT/helper behavior.

## Test and Build Signals
Build signals include conntrack core plus optional NAT/helper/label/accounting configs. Runtime signals include correct connection creation/confirmation, timeout refresh, deletion reporting, hash resize, namespace get/put, per-net counts, and no refcount or RCU warnings under flow churn.
