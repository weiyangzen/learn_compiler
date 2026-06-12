# Research: sources/linux/include/linux/netfilter_ipv4.h

## Purpose
Declares IPv4-specific netfilter helpers for routing and checksum handling around hook processing.

## Important APIs/Data Structures
`ip_rt_info` records source, destination, TOS, output interface, mark, and XFRM transform flags for route reconstruction. `ip_route_me_harder()` reroutes a modified skb. With `CONFIG_INET`, `nf_ip_checksum()` delegates checksum verification and `nf_ip_route()` performs route lookup; without it, route lookup returns `-EOPNOTSUPP`.

## Control Flow
IPv4 netfilter/NAT code that changes headers calls reroute helpers before reinjecting/transmitting packets. Queueing or hook code can call checksum helpers based on hook and protocol offsets.

## Dependencies
Includes UAPI IPv4 netfilter definitions and depends on inet, dst, flow, skb, sock, and net namespace types through consumers.

## Integration Points
Used by IPv4 NAT/mangle, packet queue reinjection, and x_tables table code needing IPv4 hook counts.

## Risks
Rerouting after header mutation must preserve marks, output interfaces, and XFRM state. Disabled `CONFIG_INET` stubs mean callers must handle unsupported route operations.

## Test/Build Signals
Build with and without `CONFIG_INET`. Runtime tests should alter IPv4 destination/source via netfilter and verify route recalculation, checksum validation, and queue reinjection.
