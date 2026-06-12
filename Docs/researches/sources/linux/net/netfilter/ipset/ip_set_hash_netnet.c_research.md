# Research: sources/linux/net/netfilter/ipset/ip_set_hash_netnet.c

## Purpose
This file implements `hash:net,net`, an ipset type storing two network prefixes as a two-dimensional key. It supports `nomatch`, create-time netmask/bitmask options, and IPv4 range expansion for both network dimensions.

## Important APIs/Data Structures
`struct hash_netnet4_elem` stores two IPv4 addresses in a union that permits combined `ipcmp`, `nomatch`, and two CIDRs in a union with `ccmp`. `struct hash_netnet6_elem` mirrors that with two `union nf_inet_addr` values. The file enables `IP_SET_HASH_WITH_NETS`, `IP_SET_HASH_WITH_NETMASK`, `IP_SET_HASH_WITH_BITMASK`, and `IPSET_NET_COUNT 2`. Reset helpers preserve the inner network while generated code iterates outer prefix state.

## Control Flow
Packet-path `kadt` initializes both CIDRs from generated net metadata, reads two packet addresses from dimensions one and two, applies prefix masks and bitmasks, and dispatches. Userspace `uadt` parses `IP`, `IP2`, optional `CIDR`, `CIDR2`, optional range endpoints, flags, and extensions. IPv4 range mode nests conversion of first and second ranges into CIDR chunks, using `h->next.ip[0/1]` for retry. IPv6 rejects range endpoints and handles single prefixes only.

## Dependencies
It depends on ipset core, `pfxlen.h`, IPv4/IPv6 netmask helpers, netlink helpers, `ip_set_hash.h`, and the generated hash implementation.

## Integration Points
The module registers `hash:net,net` with feature bits `IPSET_TYPE_IP | IPSET_TYPE_IP2 | IPSET_TYPE_NOMATCH`. The create policy accepts `NETMASK` and nested `BITMASK`; add/delete/test policy accepts both network CIDR attributes and flags.

## Risks
Both IPv4 addresses are affected by the same create-time bitmask, and IPv6 rejects a host `/128` all-zero first address when masked. Nested IPv4 range expansion can be large and is bounded by `IPSET_MAX_RANGE`. `nomatch` is not part of equality but changes match result handling.

## Test/Build Signals
Compile and load `hash:net,net`. Test two-prefix add/test/list, bitmask/netmask create options, `nomatch`, IPv4 ranges on either or both dimensions, invalid CIDRs, IPv6 range rejection, zero-address masking behavior, and module unregister with `rcu_barrier()`.
