# Research: sources/linux/net/netfilter/ipset/ip_set_hash_ipportnet.c

## Purpose
This file implements `hash:ip,port,net`, which stores an IP address, protocol/port, and a second network prefix. It supports `nomatch` entries and range expansion for IPv4 userspace additions.

## Important APIs/Data Structures
`struct hash_ipportnet4_elem` contains `ip`, `ip2`, `port`, packed `cidr:7`, `nomatch:1`, and `proto`; IPv6 uses two `union nf_inet_addr` addresses with the same port/proto and packed prefix fields. The file defines `IP_SET_HASH_WITH_NETS_PACKED`, `IP_SET_HASH_WITH_PROTO`, and `IP_SET_HASH_WITH_NETS`, allowing generated code to maintain prefix lookup tables and protocol-aware matching. `data_set_flags`, `data_reset_flags`, and `do_data_match` implement `IPSET_FLAG_NOMATCH`.

## Control Flow
Packet-path `kadt` initializes the second-network CIDR from the set's stored nets table, extracts the packet port/proto and two packet addresses, masks the second address, and dispatches. Userspace `uadt` validates `IP`, `IP2`, `PORT`, optional `IP_TO`, `PORT_TO`, `IP2_TO`, `CIDR`, `CIDR2`, flags, and extensions. IPv4 can iterate first-IP ranges, port ranges, and second-IP ranges converted to CIDR chunks. IPv6 rejects IP ranges but allows a port range for port protocols.

## Dependencies
The module depends on ipset core, netlink helpers, `ip_set_getport.h`, `pfxlen.h`, IPv4/IPv6 address masking helpers, and generated hash support.

## Integration Points
`hash_ipportnet_type` registers feature bits for IP, port, second IP, and `nomatch`. Userspace sees `CIDR2` for the network dimension and `CADT_FLAGS` for `nomatch`; packet matching uses the generated net-aware lookup path.

## Risks
The stored CIDR is `cidr - 1`, so off-by-one mistakes around `/1`, `/32`, and `/128` would corrupt list output or matching. IPv4 range expansion across three axes can hit `IPSET_MAX_RANGE`; retry state stores IP, port, and second IP. `nomatch` flips normal match results through `ip_set_enomatch`.

## Test/Build Signals
Compile the module and verify generated `hash_ipportnet4/6` symbols. Test IPv4 second-network CIDR/ranges, first-IP and port ranges, `nomatch` add/test behavior, IPv6 CIDR2 and port ranges, malformed CIDR zero or over host mask, and list output showing `CADT_FLAGS`.
