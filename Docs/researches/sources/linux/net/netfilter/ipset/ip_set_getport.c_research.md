# Research: sources/linux/net/netfilter/ipset/ip_set_getport.c

## Purpose
This helper extracts Layer-4 port-like values from IPv4 and IPv6 skbs for ipset types that match on ports. It handles non-linear skbs and exports IPv4/IPv6 helper functions to set modules.

## Important APIs/Data Structures
- `get_port()` reads TCP, SCTP, UDP, UDPLite, ICMP, and ICMPv6 headers using `skb_header_pointer()`.
- `ip_set_get_ip4_port()` exports IPv4 extraction and handles fragment-offset rules.
- `ip_set_get_ip6_port()` is compiled when IPv6 iptables support is enabled and uses `ipv6_skip_exthdr()` before extraction.
- ICMP and ICMPv6 encode type/code into a 16-bit value.

## Control Flow
The IPv4 entry obtains the protocol and transport offset from the IP header. If the packet is a non-initial fragment for a protocol whose ports are unavailable, it returns false; for other protocols it can return the protocol number without a port. Otherwise it delegates to `get_port()`. The IPv6 entry walks extension headers, rejects later fragments, then delegates to `get_port()`.

## Dependencies
The file depends on skbuff header access, IPv4/IPv6 headers, TCP/UDP/SCTP/ICMP header definitions, IPv6 extension-header parsing, and ipset getport declarations.

## Integration Points
`ip_set_bitmap_port.c` uses these helpers through `ip_set_getport.h` to extract source or destination ports for packet-side matching. Other port-aware ipset modules in the same directory can use the exported symbols.

## Risks
Non-linear skb handling depends on correct header lengths and offsets. Fragment handling intentionally refuses transport ports for non-initial fragments. Callers must interpret the returned protocol; `bitmap:port` further restricts successful matches to TCP and UDP.

## Test/Build Signals
Build with `CONFIG_IP_SET`; IPv6 helper coverage requires `CONFIG_IP6_NF_IPTABLES`. Exercise TCP/UDP/SCTP/UDPLite/ICMP/ICMPv6, non-linear skbs, IPv4 non-initial fragments, IPv6 extension headers, and truncated packets where `skb_header_pointer()` returns NULL.
