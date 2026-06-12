# Research: sources/linux/net/netfilter/ipset/ip_set_hash_netport.c

## Purpose
This file implements `hash:net,port`, combining an IP network prefix with protocol and port. It supports `nomatch`, protocol-aware lookup, IPv4 range input, and IPv6 single-prefix plus port-range operations.

## Important APIs/Data Structures
`struct hash_netport4_elem` stores `ip`, `port`, `proto`, packed `cidr:7`, and `nomatch:1`; the IPv6 version uses `union nf_inet_addr ip`. The file defines `IP_SET_HASH_WITH_PROTO`, `IP_SET_HASH_WITH_NETS`, and `IP_SET_HASH_WITH_NETS_PACKED`. List callbacks emit `IP`, `PORT`, `CIDR`, `PROTO`, and optional `CADT_FLAGS`.

## Control Flow
Kernel `kadt` initializes CIDR from the set nets table, extracts transport port/protocol, masks the packet IP, and dispatches. Userspace `uadt` requires `IP`, `PORT`, and `PROTO`, accepts optional CIDR, `IP_TO`, `PORT_TO`, flags, and extensions. IPv4 range mode converts IP ranges to CIDR blocks and optionally iterates ports. IPv6 rejects IP ranges but can iterate port ranges when the protocol supports ports. ICMP/ICMPv6 retain port-like type/code storage; other non-port protocols clear the port.

## Dependencies
Dependencies are ipset core, `ip_set_getport.h`, `pfxlen.h`, netlink helpers, protocol helpers, address masking, `ip_set_hash.h`, and generated hash code.

## Integration Points
`hash_netport_type` registers `IPSET_TYPE_IP | IPSET_TYPE_PORT | IPSET_TYPE_NOMATCH`, dimension two. It integrates with packet protocol parsing and userspace `CADT_FLAGS` for `nomatch`.

## Risks
The packed CIDR representation stores `cidr - 1`, so every path must add or subtract one consistently. Missing protocol is rejected, and non-port protocols can make `PORT_TO` irrelevant. IPv4 full-range checks and retry state must prevent unbounded expansion.

## Test/Build Signals
Build and load `hash:net,port`. Test TCP/UDP/SCTP/UDPLITE, ICMP/ICMPv6, non-port protocols, IPv4 network and port ranges, IPv6 port ranges, `nomatch`, invalid CIDRs, duplicate handling, and list output showing CIDR and protocol.
