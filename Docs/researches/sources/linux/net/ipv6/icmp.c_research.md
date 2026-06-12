# Research: sources/linux/net/ipv6/icmp.c

## Purpose
`icmp.c` implements ICMPv6 input, output, error notification, echo replies, rate limiting, sysctls, and protocol registration. It is the IPv6 control-plane path for Packet Too Big, unreachable, time exceeded, parameter problem, echo, Neighbor Discovery, MLD, and upper-layer error delivery.

## Important APIs/data structures
Key APIs include `icmp6_send()`, `icmpv6_notify()`, `icmpv6_param_prob_reason()`, `ip6_err_gen_icmpv6_unreach()`, `icmpv6_flow_init()`, `icmpv6_err_convert()`, `icmpv6_init()`, and sysctl table helpers. Per-CPU raw control sockets live in `ipv6_icmp_sk`. `icmpv6_protocol` registers the ICMPv6 handler and error handler.

## Control flow
Inbound `icmpv6_rcv()` validates XFRM policy and checksum, pulls the ICMP header, updates stats, and dispatches by type. Echo requests go to `icmpv6_echo_reply()`, error messages go to `icmpv6_notify()` for extension-header skipping and upper-layer error callbacks, Neighbor Discovery and MLD are delegated to their own handlers. Outbound `icmp6_send()` checks source/destination eligibility, rate limits globally and per-destination, selects a source and route, optionally appends RFC 4884/5837 extensions, and sends through `ip6_append_data()`.

## Dependencies
Dependencies include IPv6 routing, XFRM policy, rawv6/ping/transport error handlers, Neighbor Discovery, MLD, Segment Routing ICMP helpers, netfilter conntrack attachment, rate-limit peers, sysctl, per-net IPv6 settings, and checksum helpers.

## Integration points
IPv6 protocols call `icmp6_send()` for errors. Protocol tables use `icmpv6_protocol` for receive and quoted-error handling. Datagram/raw sockets receive errors via upper-layer handlers and raw ICMP notification. Sysctl initialization exposes ICMPv6 tuning knobs per namespace.

## Risks
ICMP error generation must avoid replying to ICMP errors, invalid sources, multicast cases except allowed exceptions, and anycast unless configured. Rate limiting must not suppress required loopback/control traffic. Extension generation must fit within minimum MTU room and not overwrite existing RFC 4884 extensions.

## Test/build signals
Build signals are per-CPU control socket creation and `inet6_add_protocol(IPPROTO_ICMPV6)`. Tests should cover checksum failure stats, echo ignore knobs, multicast/anycast behavior, Packet Too Big PMTU updates, parameter-problem drops, upper-layer error notification, rate-mask/sysctl behavior, RFC 4884 extensions, and cleanup deregistration.
