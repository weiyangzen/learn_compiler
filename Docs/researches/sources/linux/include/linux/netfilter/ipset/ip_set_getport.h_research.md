# Research: sources/linux/include/linux/netfilter/ipset/ip_set_getport.h

## Purpose
`ip_set_getport.h` declares helpers for extracting transport-layer ports from IPv4 and IPv6 skbs for ipset packet matching. It also identifies which protocol numbers carry ports understood by ipset.

## Important APIs/Data Structures
- `ip_set_get_ip4_port()` extracts source or destination port and protocol from an IPv4 skb.
- `ip_set_get_ip6_port()` does the same for IPv6 when `CONFIG_IP6_NF_IPTABLES` is enabled; otherwise an inline stub returns `false`.
- `ip_set_proto_with_ports()` returns true for TCP, SCTP, UDP, and UDPLITE.

## Control Flow
Callers first parse packet direction and protocol context, then call the IPv4 or IPv6 extraction helper. If the helper returns `true`, the output `__be16` port and `u8` protocol can be used to form an ipset lookup key. `ip_set_proto_with_ports()` is a fast switch-based filter before port-specific matching.

## Dependencies
The header depends on `struct sk_buff`, kernel integer types, and UAPI IP protocol constants. IPv6 extraction is config-gated by `CONFIG_IP6_NF_IPTABLES`.

## Integration Points
This file is used by ipset set types with port dimensions, such as IP-port and net-port variants. It connects skb transport parsing to the generic ipset add/delete/test machinery declared in `ip_set.h`.

## Risks
Malformed, fragmented, or non-linear skbs can make port extraction fail, so callers must honor the boolean result. IPv6 support silently compiles to a false-returning stub when the config option is absent. Protocol filtering only covers known port-bearing protocols and must match the extractor implementation.

## Test/Build Signals
Build with and without `CONFIG_IP6_NF_IPTABLES`. Packet tests should cover TCP, UDP, UDPLITE, SCTP, unsupported protocols, source versus destination extraction, IPv4/IPv6 packets, fragments, and short headers.
