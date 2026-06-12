# Research: sources/linux/include/net/hotdata.h

## Purpose
Collects read-mostly networking fast-path data and tunables into a cache-conscious global `net_hotdata` structure.

## Important APIs/Data Structures
`struct skb_defer_node` stores per-CPU deferred skb lists and counts. `struct net_hotdata` contains packet/offload protocol registrations for IPv4/IPv6 TCP/UDP, offload base list, skb slab caches, optional RPS data, deferred skb nodes, GRO batch size, NAPI budgets, backlog and qdisc weights, skb fragment limits, and per-CPU memory reservation sysctls. Macros expose protocol hash secrets through `net_hotdata`.

## Control Flow
The header provides no algorithms; it centralizes global state that hot paths read. Protocol registration and sysctl code initialize or update fields, while receive/transmit/GRO paths read them.

## Dependencies
Depends on lockless list, netdevice, protocol definitions, and optional RPS types.

## Integration Points
Used by GRO batching, protocol demux/offload tables, skb allocation caches, RPS, deferred skb freeing, and network sysctl fast paths.

## Risks
This is shared fast-path global state; writes must respect concurrency expectations of readers. Cacheline placement matters for performance. Conditional IPv6 and RPS members mean code must follow the same config guards as the struct.

## Test/Build Signals
Signals include builds across IPv4/IPv6/RPS configurations, protocol secret macro users compiling, GRO batch sysctl behavior, and fast-path benchmarks showing no regression from layout changes.
