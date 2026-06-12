# Research: sources/linux/net/netfilter/ipset/ip_set_hash_ip.c

## Purpose
This module implements the `hash:ip` ipset type for IPv4 and IPv6 addresses. It supports arbitrary hash-backed address storage, optional netmask/bitmask normalization, timeouts, counters, comments, forceadd, skbinfo, bucketsize, and initval revisions.

## Important APIs/Data Structures
- `struct hash_ip4_elem` stores one nonzero IPv4 address.
- `struct hash_ip6_elem` stores one nonzero IPv6 address in `union nf_inet_addr`.
- Local equality/list/next helpers are supplied to `ip_set_hash_gen.h`.
- `hash_ip_type` registers the `hash:ip` set type with revision range 0..6 and `IPSET_CREATE_FLAG_BUCKETSIZE` for the newest revision.

## Control Flow
The file includes the hash generator for IPv4, defines packet and userspace ADT adapters, then includes it again for IPv6 with `IP_SET_EMIT_CREATE` to generate the shared create function. Kernel ADT extracts packet source/destination IP, applies the configured bitmask, rejects zero addresses, and dispatches. IPv4 userspace ADT supports single IP, range, and CIDR expansion with retry continuation through `h->next`; IPv6 userspace ADT accepts one address and rejects ranges except host CIDR.

## Dependencies
The module depends on jhash/random through the generator, IPv4/IPv6 address helpers, `pfxlen.h`, netlink parsing, Netfilter family constants, ipset core extension helpers, and `ip_set_hash_gen.h`.

## Integration Points
It registers through `ip_set_type_register()` and is selected by `CONFIG_IP_SET_HASH_IP`. The generated IPv4/IPv6 variants are chosen during create based on set family. Packet and userspace calls enter through ipset core variant dispatch.

## Risks
Zero addresses are not storable. IPv4 range expansion is bounded by `IPSET_MAX_RANGE` and uses `h->next` for retry after resize; mistakes here can skip or repeat elements. Netmask and bitmask are mutually constrained in the generated create path and affect both packet and userspace normalization. IPv6 deliberately does not support ranges, which userspace must handle as an error.

## Test/Build Signals
Build with `CONFIG_IP_SET_HASH_IP` for IPv4 and IPv6 families. Test create with default and custom hashsize/maxelem/bucketsize/initval, netmask, bitmask, timeout and extensions; add/delete/test/list single addresses, IPv4 ranges/CIDRs, resize retry behavior, zero-address rejection, and IPv6 range rejection.
