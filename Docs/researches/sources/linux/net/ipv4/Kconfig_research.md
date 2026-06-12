# Research: sources/linux/net/ipv4/Kconfig

## Purpose
This Kconfig file defines build-time IPv4 networking features, including multicast, advanced routing, tunneling, multicast routing, SYN cookies, IPsec transforms, diagnostic sockets, and TCP congestion-control choices.

## Important APIs and Data Structures
- Routing and multicast options include `IP_MULTICAST`, `IP_ADVANCED_ROUTER`, `IP_MULTIPLE_TABLES`, `IP_ROUTE_MULTIPATH`, `IP_PNP*`, and `IP_MROUTE*`.
- Tunnel options include `NET_IPIP`, `NET_IPGRE_DEMUX`, `NET_IPGRE`, `NET_IPVTI`, `NET_UDP_TUNNEL`, `NET_FOU`, and `NET_FOU_IP_TUNNELS`.
- IPsec options include `INET_AH`, `INET_ESP`, `INET_ESP_OFFLOAD`, `INET_ESPINTCP`, `INET_IPCOMP`, `INET_XFRM_TUNNEL`, and `INET_TUNNEL`.
- Socket diagnostics are controlled by `INET_DIAG`, `INET_TCP_DIAG`, `INET_UDP_DIAG`, `INET_RAW_DIAG`, and `INET_DIAG_DESTROY`.
- TCP congestion-control options are grouped under `TCP_CONG_ADVANCED`, with defaults selected through the `DEFAULT_TCP_CONG` string.
- Security/authentication options include `TCP_AO` and `TCP_MD5SIG`.

## Control Flow
There is no runtime control flow. During configuration, boolean/tristate choices select which IPv4 objects and feature code compile. Choice blocks set the default TCP congestion-control string based on enabled algorithms.

## Dependencies
The file expresses dependencies and selects across networking, crypto, XFRM, stream parser, and FIB infrastructure. Examples include `INET_AH` selecting `XFRM_AH`, `INET_ESP` selecting `XFRM_ESP`, `NET_IPVTI` selecting `XFRM`, and `TCP_AO` selecting crypto utilities and `TCP_SIGPOOL`.

## Integration Points
`sources/linux/net/ipv4/Makefile` consumes many of these symbols to include objects such as `ah4.o`, `xfrm4_*`, tunnel modules, diagnostics, congestion-control implementations, and `cipso_ipv4.o` through `CONFIG_NETLABEL`.

## Risks
Feature interactions are broad: enabling tunnels or IPsec can select lower-level tunnel/XFRM support, while congestion-control defaults must match actually enabled algorithms. Some help text is duplicated in the inspected snapshot, including a duplicated `bool "IP: PIM-SM version 2 support"` and duplicated `help` marker under `TCP_CONG_NV`; these are build/config parser signals to verify in this source subset.

## Test and Build Signals
Build validation should include representative configurations: minimal IPv4, advanced router with policy routing, IPsec AH/ESP, NetLabel/CIPSO, BPF TCP congestion control prerequisites, and advanced/default congestion choices. Kconfig parser warnings are important signals because this file directly controls object inclusion for several files in this work item.
