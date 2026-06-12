# Research: sources/linux/net/netfilter/ipset/ip_set_hash_ipport.c

## Purpose
This file implements the `hash:ip,port` ipset type. It matches an IP address together with transport protocol and port, with optional IPv4/IPv6 address masking and userspace range expansion.

## Important APIs/Data Structures
`struct hash_ipport4_elem` stores `__be32 ip`, `__be16 port`, `u8 proto`, and padding. `struct hash_ipport6_elem` stores the same port/protocol fields with `union nf_inet_addr ip`. The file enables `IP_SET_HASH_WITH_NETMASK` and `IP_SET_HASH_WITH_BITMASK`, so the generated hash code carries netmask/bitmask create-time configuration. The `hash_ipport_type` registration advertises `IPSET_TYPE_IP | IPSET_TYPE_PORT`, dimension two, `IPSET_ATTR_PROTO`, `IPSET_ATTR_NETMASK`, `IPSET_ATTR_BITMASK`, bucket-size, timeout, counters, comments, and skbinfo policies.

## Control Flow
`hash_ipport*_kadt` extracts the selected packet address and transport port via `ip_set_get_ip4_port` or `ip_set_get_ip6_port`, applies the set bitmask to the IP, rejects an all-zero masked address, and dispatches to generated ADT operations. Userspace `uadt` validates IP, port, optional `PORT_TO`, protocol, CIDR/range attributes, and extensions. IPv4 can iterate across both IP and port ranges, saving `h->next.ip` and `h->next.port` on `-ERANGE`. IPv6 rejects IP ranges, allows only host CIDR, but can iterate a port range for protocols with ports.

## Dependencies
The code depends on ipset core, `ip_set_getport.h`, `pfxlen.h`, `ip_set_hash.h`, netlink helpers, IPv4/IPv6 helpers, and the generated hash backend.

## Integration Points
The type is registered as `hash:ip,port` at module load and consumed by kernel packet path matches and userspace ipset netlink commands. Protocol semantics come from `ip_set_proto_with_ports`; ICMP/ICMPv6 are treated as port-bearing special cases and other non-port protocols zero the stored port.

## Risks
Protocol/port normalization is subtle: omitting `PROTO` is an error, proto zero is invalid, and non-port protocols intentionally ignore the port. Bitmasking can turn an address into zero and cause `-EINVAL`. Range loops must preserve retry state correctly to avoid skipped entries after resize/retry.

## Test/Build Signals
Compile with ipset hash support and verify `hash:ip,port` module registration. Exercise TCP/UDP/SCTP/UDPLITE, ICMP, non-port protocols, IPv4 IP+port ranges, IPv6 port ranges, bitmask/netmask creation, list output, duplicate adds, and invalid zero/missing protocol cases.
