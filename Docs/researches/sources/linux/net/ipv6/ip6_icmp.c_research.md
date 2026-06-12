# Research: sources/linux/net/ipv6/ip6_icmp.c

## Purpose
`ip6_icmp.c` provides `icmpv6_ndo_send()`, a netdevice-oriented ICMPv6 send helper that cooperates with netfilter NAT when IPv6 and conntrack NAT are enabled.

## Important APIs/Data Structures
The only substantive function is `icmpv6_ndo_send()`, exported under `CONFIG_IPV6` and `CONFIG_NF_NAT`. It uses `struct nf_conn`, `enum ip_conntrack_info`, `enum ip_conntrack_dir`, `struct inet6_skb_parm`, and `icmp6_send()`.

## Control Flow
The helper first checks whether the incoming skb has a conntrack entry with NAT status. Without NAT it directly calls `icmp6_send()`. With NAT it clones shared skbs if needed, validates and makes the IPv6 header writable, temporarily rewrites the source address to the original conntrack tuple source for the packet direction, sends the ICMPv6 message, restores the original source, and consumes any clone.

## Dependencies
The file depends on ICMPv6, netdevice/skb helpers, mutex/spinlock headers, and netfilter conntrack/NAT when enabled.

## Integration Points
IPv6 tunnel and device-level error paths call `icmpv6_ndo_send()` to emit ICMPv6 errors while preserving NAT-correct addressing. Without NAT support this symbol is not built from this file.

## Risks
The function mutates the skb IPv6 source address temporarily, so writability and restoration are critical. Shared skbs must be cloned before mutation. Bounds checks around network header and tail pointers protect against malformed packets in error paths.

## Test/Build Signals
Build signals require `CONFIG_IPV6` and `CONFIG_NF_NAT`. Runtime signals include ICMPv6 errors generated for NATed flows using the original tuple source, non-NAT flows falling back to direct `icmp6_send()`, and safe handling of shared or malformed skbs.
