# Research: sources/linux/net/bridge/netfilter/ebt_ip.c

## Purpose
This file implements the legacy ebtables `ip` match for IPv4 bridge frames. It matches TOS, source and destination IPv4 address masks, protocol, transport ports, ICMP type/code, and IGMP type.

## Important APIs/data structures
The module registers `struct xt_match ebt_ip_mt_reg` and consumes `struct ebt_ip_info`. It uses `struct iphdr`, a local `union pkthdr` for TCP/UDP-like ports and ICMP/IGMP fields, and `skb_header_pointer()` for safe reads.

## Control flow
The match reads the IPv4 header, applies requested TOS and address mask checks, then optionally checks protocol. If protocol-specific fields are requested, it rejects non-first fragments, reads the next header at `ihl * 4`, and applies port, ICMP, or IGMP range checks with inversion support. The check function requires the containing ebtables entry to match IPv4 EtherType and validates bitmasks, port protocol compatibility, and range ordering.

## Dependencies
It depends on xtables, ebtables, IPv4 header definitions, transport protocol constants, and UAPI `ebt_ip.h`.

## Integration points
It is built by `CONFIG_BRIDGE_EBT_IP` and used by legacy bridge rules before or during bridge forwarding. It complements ARP, IPv6, VLAN, and generic Ethernet matches.

## Risks
Transport field matching without protocol validation would be unsafe, so the check path enforces protocol compatibility. Fragmented IPv4 packets after the first fragment cannot match port or ICMP/IGMP fields. Truncated headers must return false without unsafe access.

## Test/build signals
Build with `CONFIG_BRIDGE_EBT_IP`. Runtime tests should cover TOS, source/destination masks, TCP/UDP/UDPLite/SCTP/DCCP port ranges, ICMP ranges, IGMP ranges, inversion, invalid ranges, invalid protocol pairings, and fragmented packets.
