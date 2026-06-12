# Research: sources/linux/net/ipv6/ipv6_sockglue.c

## Purpose
This file implements the IPv6 `setsockopt()` and `getsockopt()` surface for sockets. It manages sticky extension headers, multicast and anycast memberships, multicast source filters, router-alert subscriptions, PMTU and hop-limit options, flow labels, ancillary receive options, IPv6-to-IPv4 socket conversion, and delegation to multicast routing, XFRM, IPv4, or netfilter socket options.

## Important APIs/data structures
- `ipv6_setsockopt()`, `do_ipv6_setsockopt()`, `ipv6_getsockopt()`, and `do_ipv6_getsockopt()` are the exported option handlers.
- `ip6_ra_chain` plus `ip6_ra_lock` store raw-socket router-alert listeners; `ip6_ra_control()` registers or removes entries.
- `ipv6_update_options()` atomically replaces `inet6_sk(sk)->opt`, resets dst cache, and updates TCP extension-header MSS accounting.
- Multicast helpers handle `group_req`, `group_source_req`, `group_filter`, compat variants, MLDv2 source filters, joins, leaves, block/unblock, and msfilter get/set.
- Sticky extension header handling uses `struct ipv6_txoptions`, `ipv6_renew_options()`, and validation for routing headers including SRH.

## Control flow
The public wrappers first route `SOL_IP` options for non-raw sockets to IPv4 handlers and reject non-IPv6 levels. `do_ipv6_setsockopt()` handles multicast-routing options first, then applies several lockless scalar options with `WRITE_ONCE()` or socket bit operations. More complex mutations take the socket option lock, recheck that the socket is still IPv6, and update socket family, receive option bits, sticky tx options, multicast/anycast membership, router-alert state, flow labels, or XFRM policy. Unknown IPv6 options can fall through to netfilter.

`do_ipv6_getsockopt()` mirrors the option surface: multicast routing is delegated first, some options synthesize ancillary data from saved packet options, sticky extension headers are copied under the socket lock, route-dependent MTU/hop-limit values read the socket dst under RCU, flow-label GET is delegated to the flowlabel manager, and remaining booleans/scalars are copied back with truncated integer length.

## Dependencies
The file depends on socket core locking/copy helpers, IPv6 per-socket state, multicast and anycast APIs, multicast routing APIs, datagram ancillary-control parsing, TCP/UDP protocol switching, route/dst helpers, flowlabel management, XFRM user policy, Segment Routing validation, PSP overhead accounting, netfilter socket option fallback, compat structures, and namespace capability checks.

## Integration points
Transport protocols call these handlers through IPv6 socket ops. `ip6_output.c` consumes many configured values: hop limit, multicast hops/interface, PMTU discovery, autolabel, DONTFRAG, sticky packet info, and sticky extension headers. Router-alert registration is consumed by IPv6 forwarding. Multicast joins feed MLD state, and multicast-routing options feed `ip6mr.c`. `IPV6_ADDRFORM` migrates established v4-mapped TCP/UDP sockets to IPv4 protocol ops.

## Risks
This is a broad user ABI with many structure-size and compat corner cases. Some options are intentionally lockless, so fields must use bitops or `READ_ONCE()`/`WRITE_ONCE()` consistently. Sticky extension headers require privilege checks, length validation, SRH validation, memory accounting, RCU replacement, and route cache invalidation. `IPV6_ADDRFORM` changes protocol/socket ops and must reject busy or incompatible sockets. Multicast source filters must guard optmem limits and integer overflows. Router-alert entries hold socket references and must be removed correctly.

## Test/build signals
Build with IPv6, TCP, UDP, multicast, multicast routing, XFRM, Segment Routing, netfilter, compat, and PSP options where available. Runtime tests should cover scalar IPv6 sockopts, sticky extension header set/get and removal, SRH validation failure, multicast join/drop/source filters including compat paths, anycast join/drop, router-alert delivery and removal, flowlabel manager set/get, PMTU and path MTU reads, `IPV6_ADDRFORM` conversion, netfilter fallback, and concurrent gets/sets during send.
