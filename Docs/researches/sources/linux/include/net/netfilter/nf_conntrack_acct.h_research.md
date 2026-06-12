# Research: sources/linux/include/net/netfilter/nf_conntrack_acct.h

## Purpose
This header defines the optional conntrack accounting extension for per-direction packet and byte counters.

## Important APIs and Data Structures
`struct nf_conn_counter` stores packets and bytes atomically; `struct nf_conn_acct` contains counters for both directions. Helpers find or add the extension, query/set per-net accounting enablement, add packet/byte deltas, update from an skb, and initialize per-net accounting state.

## Control Flow
When accounting is enabled for a net namespace, new conntracks can receive the ACCT extension. Packet paths call update helpers with direction and skb length, and readers fetch counters from the extension if present.

## Dependencies
It depends on `nf_conntrack_extend.h`, `nf_conntrack.h`, atomic64 counters, sk_buffs, and per-net conntrack state.

## Integration Points
It integrates conntrack with nftables/iptables accounting, ctnetlink dumps, and per-net sysctl/default accounting settings.

## Risks
Counters may be absent when accounting was disabled at allocation time, so readers must handle `NULL`. Atomic updates avoid locking but still require consistent direction indexing.

## Test and Build Signals
Build signals include conntrack accounting enabled and disabled paths. Runtime signals include counters increasing per direction and per-net enable/disable affecting new connections.
