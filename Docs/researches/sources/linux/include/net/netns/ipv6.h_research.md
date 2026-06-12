# Research: sources/linux/include/net/netns/ipv6.h

## Purpose
Defines IPv6 per-network-namespace state, including dst ops, route and ICMP sysctls, device configuration, fragment queues, FIB tables, route GC, sockets, flow labels, multicast routing, segment routing, IOAM, address labels, and optional netfilter fragment state.

## Important APIs/Data Structures
`struct netns_sysctl_ipv6` stores sysctl headers and IPv6 route, flowlabel, ICMPv6, bind, option-length, segment-routing, IOAM, and notification knobs. `struct netns_ipv6` stores dst ops, sysctl block, devconf, peers, fqdir, null route entries, stats, FIB timers/tables/walkers, sockets, address lists, multicast routing state, notifier ops, flowlabel and address-label state, and IOAM/seg6 data. `struct netns_nf_frag` exists when IPv6 defrag is enabled.

## Control Flow
Namespace setup initializes dst ops, sysctls, FIB/null routes, timers, sockets, address lists, and optional feature state. Packet paths read sysctls and route tables; background timers and work manage FIB GC and address checks.

## Dependencies
Depends on IPv6, dst ops, inet fragments, ICMPv6 constants, timers, spinlocks/rwlocks, delayed work, sockets, optional multiple tables/subtrees, multicast routing, netfilter defrag, segment routing, and IOAM.

## Integration Points
Embedded in `struct net` for IPv6 protocol, routing, ICMPv6, address configuration, multicast routing, netfilter defrag, and observability subsystems.

## Risks
FIB and route GC fields are concurrency-heavy. Sysctl layout starts after `ip6_dst_ops` by design. Optional multiple-table and subtree fields require guards. ICMPv6 ratemask uses bitmap storage and pointer state that must be initialized together.

## Test/Build Signals
Runtime signals include IPv6 route lookup and GC, sysctl changes, ICMPv6 rate limiting, address configuration work, multicast routing table behavior, and defrag fqdir creation when enabled.
