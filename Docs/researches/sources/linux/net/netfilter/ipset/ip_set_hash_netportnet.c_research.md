# Research: sources/linux/net/netfilter/ipset/ip_set_hash_netportnet.c

## Purpose
This file implements `hash:net,port,net`, a three-dimensional ipset key of first network, protocol/port, and second network. It supports `nomatch`, `/0` networks, and IPv4 range expansion across both network dimensions plus ports.

## Important APIs/Data Structures
`struct hash_netportnet4_elem` stores two IPv4 addresses through `ip[2]/ipcmp`, `port`, two CIDRs through `cidr[2]/ccmp`, `nomatch`, and `proto`; the IPv6 version uses two `union nf_inet_addr` values. The file enables `IP_SET_HASH_WITH_PROTO`, `IP_SET_HASH_WITH_NETS`, `IPSET_NET_COUNT 2`, and `IP_SET_HASH_WITH_NET0`. `hash_netportnet4_range_to_cidr` handles full IPv4 `/0` ranges specially.

## Control Flow
Packet-path `kadt` initializes both CIDRs from generated net metadata, extracts port/proto from dimension two, reads first and third packet addresses, masks both, and dispatches. Userspace `uadt` validates `IP`, `IP2`, `PORT`, `PROTO`, optional CIDRs/ranges, `PORT_TO`, flags, and extensions. IPv4 can nest first-network CIDR chunks, port iteration, and second-network CIDR chunks, saving `h->next` on range exhaustion. IPv6 rejects IP ranges but allows port-range iteration.

## Dependencies
The module depends on ipset core, `ip_set_getport.h`, `pfxlen.h`, IPv4/IPv6 mask helpers, netlink helpers, protocol helpers, and generated hash support.

## Integration Points
`hash_netportnet_type` registers features for IP, port, second IP, and `nomatch`, dimension three. It is consumed by packet classifiers using dimension one for the first network, dimension two for port/proto, and dimension three for the second network.

## Risks
This is one of the largest range-expansion paths in the group; Cartesian growth can hit `IPSET_MAX_RANGE` quickly. `/0` support requires the custom range-to-CIDR helper for IPv4. Protocol normalization can zero the port for non-port protocols, and `nomatch` changes test semantics.

## Test/Build Signals
Compile and load `hash:net,port,net`. Test `/0`, dual IPv4 ranges, port ranges, `nomatch`, invalid CIDRs over host mask, IPv6 single-prefix and port-range cases, duplicate behavior, list output, and retry/resume after `-ERANGE`.
