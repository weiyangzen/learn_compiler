# Research: sources/linux/net/ipv6/Kconfig

## Purpose
This Kconfig file defines the IPv6 networking feature menu and configuration symbols for IPv6 core support, IPsec transforms, tunnels, multicast routing, Segment Routing, RPL, IOAM, and related optional features.

## Important APIs/data structures
- `menuconfig IPV6` gates the whole file and defaults IPv6 to enabled.
- IPsec-related symbols include `INET6_AH`, `INET6_ESP`, `INET6_ESP_OFFLOAD`, `INET6_ESPINTCP`, `INET6_IPCOMP`, `INET6_XFRM_TUNNEL`, and `INET6_TUNNEL`.
- Tunnel and mobility symbols include `IPV6_MIP6`, `IPV6_ILA`, `IPV6_VTI`, `IPV6_SIT`, `IPV6_SIT_6RD`, `IPV6_TUNNEL`, `IPV6_GRE`, `IPV6_FOU`, and `IPV6_FOU_TUNNEL`.
- Routing feature symbols include `IPV6_MULTIPLE_TABLES`, `IPV6_SUBTREES`, `IPV6_MROUTE`, `IPV6_MROUTE_MULTIPLE_TABLES`, and `IPV6_PIMSM_V2`.
- Programmable/extension features include `IPV6_SEG6_LWTUNNEL`, `IPV6_SEG6_HMAC`, `IPV6_SEG6_BPF`, `IPV6_RPL_LWTUNNEL`, and `IPV6_IOAM6_LWTUNNEL`.

## Control flow
Kconfig evaluation first asks for `IPV6`; all following choices are inside `if IPV6`. Individual symbols add dependencies and selects. For example, ESP offload depends on ESP and selects XFRM offload; ESP-in-TCP depends on XFRM and ESP and selects stream parser/socket message/XFRM support; IPComp selects IPv6 XFRM tunnel and generic compression support. Tunnel options select shared infrastructure such as `DST_CACHE`, `GRO_CELLS`, `NET_IP_TUNNEL`, `INET_TUNNEL`, or `LWTUNNEL`.

## Dependencies
The file encodes dependencies on crypto libraries, XFRM, netfilter, lightweight tunnel infrastructure, multicast routing common code, FIB rules, NET_FOU, NET_IPGRE_DEMUX, and IPv6 itself. Some options are tristate modules while others are bool-only feature gates.

## Integration points
These symbols directly drive `sources/linux/net/ipv6/Makefile` object inclusion and also select generic networking subsystems used outside IPv6. They affect availability of IPv6 IPsec modules, tunnel modules, route policy support, and advanced extension header processing.

## Risks
Incorrect `select` or `depends on` relationships can create build failures or invalid feature combinations. Hidden default symbols such as `INET6_XFRM_TUNNEL`, `INET6_TUNNEL`, `IPV6_FOU`, and `IPV6_FOU_TUNNEL` must stay aligned with object rules in the Makefile. Bool options nested under tristate/module features must avoid forcing unavailable code into built-in paths.

## Test/build signals
Build signals are Kconfig resolution for representative configs: IPv6 disabled, IPv6 built-in, IPv6 modular, IPsec transforms modular, tunnel-only configs, multicast routing, and Segment Routing/RPL/IOAM combinations. The strongest signal is that each enabled symbol produces the expected object or module in `net/ipv6/Makefile`.
