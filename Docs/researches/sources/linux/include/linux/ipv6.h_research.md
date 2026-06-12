# Research: sources/linux/include/linux/ipv6.h

## Purpose
This header provides kernel IPv6 configuration structures, skb helpers, per-packet control block layout, and IPv6 socket private data. It bridges UAPI IPv6 headers with networking stack internals.

## Important APIs and Data Structures
Major structures include `struct ipv6_devconf`, `struct ipv6_params`, `struct inet6_skb_parm`, `struct ipv6_pinfo`, `struct raw6_sock`, `struct udp6_sock`, `struct tcp6_sock`, and `struct tcp6_timewait_sock`. Important helpers include `ipv6_hdr()`, `inner_ipv6_hdr()`, `ipipv6_hdr()`, `ipv6_transport_len()`, `ipv6_payload_len()`, `skb_ipv6_payload_len()`, `ipv6_set_payload_len()`, `inet6_iif()`, `inet6_is_jumbogram()`, `inet6_sdif()`, `ipv6_mod_enabled()`, `inet6_sk()`, `raw6_sk()`, `inet6_rcv_saddr()`, and `inet_v6_ipv6only()`.

## Control Flow
Packet paths use skb header offsets to locate IPv6 headers and compute payload length, including GSO jumbogram conventions. Receive paths store extension-header parse results in `IP6CB(skb)`. Socket paths access `ipv6_pinfo` through protocol-specific socket wrappers.

## Dependencies
The header depends on UAPI IPv6, cacheline grouping, TCP/UDP socket headers, inet socket internals, skb helpers, and many feature flags such as IPv6, SEG6, MROUTE, MIP6, and L3 master device support.

## Integration Points
It is central to IPv6 routing, transport protocols, multicast, sysctl configuration, extension-header parsing, and socket option handling.

## Risks
The file explicitly warns not to change raw/UDP/TCP IPv6 socket member layout. Incorrect skb control-block use can corrupt routing or extension-header state.

## Test/Build Signals
Builds should cover IPv6 enabled and disabled stubs. Runtime tests should include normal payloads, jumbo/GSO payloads, L3 slave receive interface handling, socket option flags, and protocol socket casting.
