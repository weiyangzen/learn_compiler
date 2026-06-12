# Research: sources/linux/net/ipv6/netfilter/ip6t_rpfilter.c

## Purpose
`ip6t_rpfilter.c` implements the IPv6 xtables `rpfilter` match. It performs reverse-path route lookup to check whether replies to a packet would leave through the packet's ingress interface, with options for loose mode, valid mark use, accepting local routes, and inversion.

## Important APIs/Data Structures
The module registers one `struct xt_match` named `rpfilter`. Rule data is `struct xt_rpfilter_info`. Routing uses `struct flowi6`, `struct rt6_info`, `ip6_route_lookup`, route flags such as `RTF_REJECT`, `RTF_ANYCAST`, and `RTF_LOCAL`, and l3mdev helpers.

## Control Flow
The match accepts loopback packets according to inversion handling and treats unspecified source addresses as pass/fail because forwarding will drop them. `rpfilter_lookup_reverse6` constructs a reverse flow from the IPv6 source to destination, optionally includes skb mark, constrains lookup to the ingress interface for strict or link-local cases, rejects error/reject/anycast routes, optionally accepts local routes, and succeeds when the route device or l3mdev master matches ingress or loose mode is enabled.

## Dependencies
Dependencies include IPv6 FIB/route lookup, netdevice and l3mdev support, xtables, `xt_rpfilter.h`, and skb IPv6 header access.

## Integration Points
The match is restricted to the `raw` and `mangle` tables and only the `PRE_ROUTING` hook. Kconfig requires `IP6_NF_MANGLE`, `IP6_NF_RAW`, or `NFT_COMPAT` for availability.

## Risks
Reverse-path filtering can reject asymmetric routing unless loose mode is used. Link-local source handling must bind lookup to the ingress interface. Use of skb marks changes route lookup behavior and must match policy-routing expectations.

## Test/Build Signals
Build signals include registration of `rpfilter`. Runtime signals include insertion failure outside `raw` or `mangle`, `-EINVAL` for unknown options, successful strict matches for symmetric routes, and inverted/loose/local behavior matching `xt_rpfilter_info` flags.
