# Research: sources/linux/net/ipv6/ipcomp6.c

## Purpose
This module registers IPv6 IP Payload Compression Protocol support for XFRM. It supplies IPComp state initialization, input/output transform hooks, tunnel-mode companion state creation, and ICMPv6 error handling for PMTU and redirects.

## Important APIs/data structures
- `ipcomp6_type` is the `struct xfrm_type` for `IPPROTO_COMP`, using common `ipcomp_input()`, `ipcomp_output()`, and `ipcomp_destroy()` helpers.
- `ipcomp6_protocol` is the `struct xfrm6_protocol` dispatcher registered for `IPPROTO_COMP`.
- `ipcomp6_init_state()` validates XFRM mode, sets header length, initializes common IPComp state, and attaches tunnel state for tunnel mode.
- `ipcomp6_tunnel_create()` and `ipcomp6_tunnel_attach()` create or find the associated IPv6 tunnel XFRM state used by tunnel-mode IPComp.
- `ipcomp6_err()` maps ICMPv6 Packet Too Big and redirects to matching XFRM state updates.

## Control flow
Module init registers the XFRM type for `AF_INET6`, then registers the IPv6 protocol handler for `IPPROTO_COMP`, unwinding the type registration if protocol registration fails. State initialization accepts transport mode directly, adds an IPv6 header length for tunnel mode, calls generic IPComp initialization, and for tunnel mode creates or reuses an associated `IPPROTO_IPV6` tunnel state keyed by source SPI. Receive dispatch goes through `xfrm6_rcv()` and `xfrm_input()`; transform payload work is handled by shared IPComp code. Module exit deregisters the protocol and XFRM type.

## Dependencies
The file depends on XFRM state/type/protocol APIs, generic IPComp helpers, IPv6 tunnel SPI allocation and lookup, IPv6 route PMTU/redirect helpers, crypto-backed compression support, PF_KEY constants, and module registration.

## Integration points
IPsec/XFRM policy and state setup selects this type for `XFRM_PROTO_COMP` on IPv6. It cooperates with `xfrm6_tunnel` state management for tunnel mode and with IPv6 ICMP error processing for PMTU and redirect feedback. VTI and other XFRM consumers can receive IPComp traffic through the shared XFRM protocol pipeline.

## Risks
Tunnel-mode IPComp requires an associated tunnel state; failure to allocate an SPI or initialize/insert the state aborts setup. Mark handling uses the masked mark value for state lookup, so policy marks must align. Error handling trusts the ICMP offset to locate the IPComp header. Registration failure paths must preserve type/protocol consistency.

## Test/build signals
Build with IPv6 XFRM and IPComp enabled as built-in and module. Runtime tests should cover transport and tunnel mode state creation, unsupported mode rejection with extack, compression/decompression traffic, tunnel state reuse and tunnel user accounting, ICMPv6 Packet Too Big PMTU updates, redirects, module load/unload, and XFRM policy interoperability.
