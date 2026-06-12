# Research: sources/linux/net/netfilter/nf_conntrack_proto_icmpv6.c

## Purpose
This file implements IPv6 ICMP conntrack behavior, including tuple extraction/inversion, new-flow validation, error-message association, special handling for neighbor-discovery style untracked messages, redirect validation, and optional netlink/timeout support.

## Important APIs/Data Structures
- `icmpv6_pkt_to_tuple()` stores ICMPv6 type, code, and identifier in tuple fields.
- `nf_conntrack_invert_icmpv6_tuple()` maps echo and node-information request/reply types.
- `nf_conntrack_icmpv6_packet()` validates new confirmed/unconfirmed ICMPv6 query flows and refreshes timeout.
- `nf_conntrack_icmpv6_error()` classifies ICMPv6 errors, untracked control messages, redirects, and non-error informational packets.
- `nf_conntrack_icmpv6_redirect()` validates redirect hop-limit/source and parses redirect header option before calling the shared inet error path.

## Control Flow
For normal ICMPv6 conntracks, unconfirmed new flows must be echo request or node-information query. Errors are parsed separately: checksum is verified in prerouting when enabled; some multicast listener, neighbor discovery, and router discovery messages are set `IP_CT_UNTRACKED`; redirects require hop limit 255, link-local source, code zero, and a redirect-header option; other error types call `nf_conntrack_inet_error()` with the embedded packet offset.

## Dependencies
Dependencies include IPv6 and ICMPv6 headers, IPv6 checksum, neighbor discovery structures, conntrack tuple/core/zone APIs, logging, and optional netlink/timeout support.

## Integration Points
`nf_conntrack_proto.c` selects this tracker for `IPPROTO_ICMPV6` when IPv6 is enabled. It shares `nf_conntrack_inet_error()` from the IPv4 ICMP file and uses per-net `nf_icmpv6_pernet()` timeout state exposed by standalone sysctl.

## Risks
The cttimeout descriptor uses `CTA_TIMEOUT_ICMP_MAX` as `nlattr_max` while the policy array is ICMPv6-specific, which is a build-time/API detail to watch. Redirect parsing is intentionally strict because redirects can otherwise create incorrect related state. Like ICMPv4, invalid returns mark conntrack invalid rather than enforcing a drop directly.

## Test/Build Signals
Build depends on IPv6 support. Runtime coverage should include echo and node-info flows, neighbor-discovery untracked handling, checksum failures, redirect validation failures, embedded-error association, netlink tuple parsing, and per-net timeout initialization.
