# Research: sources/linux/net/netfilter/ipset/ip_set_hash_ipportip.c

## Purpose
This file implements `hash:ip,port,ip`, a three-dimensional ipset key containing a first IP, transport protocol/port, and a second IP. It is useful for rules that bind one endpoint, a protocol port, and another endpoint address.

## Important APIs/Data Structures
`struct hash_ipportip4_elem` holds `ip`, `ip2`, `port`, `proto`, and padding. `struct hash_ipportip6_elem` mirrors that layout with two `union nf_inet_addr` addresses. Element helpers compare all key fields, emit `IPSET_ATTR_IP`, `IPSET_ATTR_IP2`, `IPSET_ATTR_PORT`, and `IPSET_ATTR_PROTO`, and store retry progress for the first IP and port. `hash_ipportip_type` registers features `IPSET_TYPE_IP | IPSET_TYPE_PORT | IPSET_TYPE_IP2` and dimension three.

## Control Flow
Packet-path `kadt` extracts port/protocol from dimension two, first address from dimension one, and second address from dimension three, then invokes the generated ADT function. Userspace `uadt` requires `IP`, `IP2`, `PORT`, and `PROTO`, parses extensions, normalizes non-port protocols by clearing the port, and dispatches directly for tests or singleton operations. IPv4 can expand first-IP ranges/CIDR and port ranges; IPv6 rejects first-IP ranges and non-host CIDR but permits port-range iteration.

## Dependencies
Dependencies are ipset core, `ip_set_getport.h`, `ip_set_hash.h`, `pfxlen.h`, netlink attribute helpers, address helpers, and `ip_set_hash_gen.h`.

## Integration Points
The module registers `hash:ip,port,ip` for both IPv4 and IPv6 through `NFPROTO_UNSPEC`. It integrates with xtables/nftables via dimension flags that choose source or destination fields for each of the three dimensions.

## Risks
Only the first IP is range-expanded in IPv4 userspace operations; `IP2` is always a concrete address. Missing protocol is rejected, proto zero is invalid, and non-port protocols discard the provided port. IPv6 range inputs return protocol errors or unsupported-range errors rather than expanding.

## Test/Build Signals
Build signals include successful generation of `hash_ipportip4` and `hash_ipportip6` variants and module load/unload. Runtime checks should add/test/delete IPv4 singletons, first-IP ranges, port ranges, IPv6 port ranges, ICMP/ICMPv6 semantics, duplicate adds, extension listing, and malformed inputs missing `IP2` or `PROTO`.
