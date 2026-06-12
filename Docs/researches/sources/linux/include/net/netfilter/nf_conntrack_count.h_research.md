# Research: sources/linux/include/net/netfilter/nf_conntrack_count.h

## Purpose
This header declares helpers for counting concurrent conntrack entries by key, used by match/limit features.

## Important APIs and Data Structures
`struct nf_conncount_list` stores a spinlock and list of tracked entries. APIs initialize/destroy count data, add an skb-derived connection to a keyed count, initialize lists, garbage-collect a list by tuple/zone, and free cached list entries.

## Control Flow
A caller creates `nf_conncount_data` with a key length, then for each packet builds key data and calls `nf_conncount_add_skb()` to update/check counts. GC walks lists to remove dead conntracks and cached entries are freed during teardown.

## Dependencies
It depends on conntrack tuples/zones, sk_buffs, spinlocks, lists, and net namespace lifetime.

## Integration Points
It integrates conntrack with nftables/iptables connection count matching and rate/limit policies.

## Risks
List locking and stale conntrack cleanup are important. Key length must match caller-provided key material, and zone handling must match conntrack lookup semantics.

## Test and Build Signals
Build signals are connlimit/conncount users compiling. Runtime signals include accurate counts per key, GC removing closed flows, and clean data destruction.
