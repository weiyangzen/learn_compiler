# Research: sources/linux/net/ipv4/ipcomp.c

## Purpose
`ipcomp.c` implements IPv4 IP Payload Compression Protocol integration for XFRM. It registers the IPv4 IPComp transform type and protocol handler, initializes IPComp states, creates/attaches companion IPIP tunnel states for tunnel-mode compression, and handles ICMP PMTU/redirect feedback for compressed flows.

## Important APIs and Data Structures
- Error path: `ipcomp4_err()`.
- Tunnel state helpers: `ipcomp_tunnel_create()` and `ipcomp_tunnel_attach()`.
- XFRM type hooks: `ipcomp4_init_state()`, `ipcomp4_rcv_cb()`, `ipcomp_type`, and `ipcomp4_protocol`.
- Module lifecycle: `ipcomp4_init()` and `ipcomp4_fini()`.
- Core structures include `struct xfrm_state`, `struct xfrm_type`, `struct xfrm4_protocol`, `struct ip_comp_hdr`, and XFRM marks/selectors.

## Control Flow
When an IPComp state is created, `ipcomp4_init_state()` validates that mode is transport or tunnel, sets header length, delegates compression-specific setup to `ipcomp_init_state()`, and for tunnel mode attaches an associated IPIP tunnel state. The attach path looks up an existing IPIP state by destination, source SPI surrogate, mark, protocol, and family; if absent, it allocates and initializes a new state, inserts it into XFRM state tables, and increments tunnel user references.

Inbound IPComp packets are registered through `ipcomp4_protocol`, which uses `xfrm4_rcv` and `xfrm_input`; completion callback currently returns success. ICMP errors enter `ipcomp4_err()`, which accepts only frag-needed and redirect, maps the compression parameter index to an SPI, looks up the matching XFRM state, then updates PMTU or redirect state.

Module initialization registers both the XFRM type and the IPv4 protocol handler; failure to register the protocol unregisters the type. Exit deregisters in reverse.

## Dependencies
This file depends on XFRM core state tables, IPComp common code (`ipcomp_init_state()`, `ipcomp_input()`, `ipcomp_output()`, `ipcomp_destroy()`), IPv4 XFRM protocol registration, ICMP, PMTU/redirect helpers, and IPIP tunnel-mode state semantics.

## Integration Points
- XFRM policy/state management uses `ipcomp_type` for AF_INET `XFRM_PROTO_COMP`.
- IPv4 protocol dispatch uses `ipcomp4_protocol` for `IPPROTO_COMP`.
- Tunnel-mode IPComp composes with an automatically managed IPIP tunnel state referenced by `x->tunnel`.
- ICMP network feedback updates the route/XFRM path through `ipv4_update_pmtu()` and `ipv4_redirect()`.

## Risks
- Tunnel companion state lifecycle depends on `tunnel_users` and XFRM references; attach failures must not leave half-initialized states.
- CPI-to-SPI conversion is specific: `htonl(ntohs(ipch->cpi))`; changing it would break state lookup.
- Only transport and tunnel modes are supported; other modes must fail with a clear extack message.
- Error handling ignores non-PMTU/non-redirect ICMP, so tests must not assume all ICMP reaches XFRM feedback.

## Test/Build Signals
- Build with IPv4 XFRM and IPComp enabled.
- Runtime tests should create transport and tunnel mode IPComp SAs, verify unsupported modes fail, pass compressed traffic through `xfrm_input`/`ipcomp_input`, exercise tunnel companion creation/reuse, and inject ICMP frag-needed and redirect packets for PMTU/redirect updates.
- Module tests should verify registration failure unwinding and clean deregistration of both XFRM type and IPv4 protocol handler.
