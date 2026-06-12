# Research: sources/linux/net/ipv4/netlink.c

## Purpose
This file contains a small rtnetlink helper for validating the `ip_proto` attribute used by route-get style requests. It constrains protocol values to the transport protocols supported by the route query path for the given address family.

## Important APIs and data structures
- `rtm_getroute_parse_ip_proto()` is the exported helper.
- Inputs are a netlink attribute carrying a `u8`, an output `u8 *ip_proto`, the route family, and `struct netlink_ext_ack` for user-facing errors.

## Control flow
The helper reads the protocol byte with `nla_get_u8()`. TCP and UDP are accepted for any family. ICMP is accepted only for `AF_INET`. ICMPv6 is accepted only for `AF_INET6` when IPv6 support is compiled in. All other values set the extended ack message to "Unsupported ip proto" and return `-EOPNOTSUPP`.

## Dependencies
The file depends on netlink attributes, rtnetlink types, IPv4 protocol constants, optional IPv6 constants, and extended ack reporting.

## Integration points
`rtm_getroute_parse_ip_proto()` is exported GPL for route netlink handlers that parse protocol-specific route lookup keys such as TCP/UDP ports or ICMP type/code.

## Risks
The helper assumes the caller has already validated attribute presence and size according to policy. Protocol acceptance is intentionally narrow, so adding route-query support for more protocols requires updating this function and downstream parsers together.

## Test and build signals
Build checks include compiling both with and without IPv6. Runtime tests should verify accepted TCP/UDP values, ICMP only on IPv4 route requests, ICMPv6 only on IPv6 route requests when enabled, and clear `-EOPNOTSUPP` extended ack behavior for unsupported protocols.
