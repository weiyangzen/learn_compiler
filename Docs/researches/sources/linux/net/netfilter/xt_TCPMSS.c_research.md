# Research: sources/linux/net/netfilter/xt_TCPMSS.c

## Purpose
`xt_TCPMSS.c` implements the `TCPMSS` target, lowering or adding TCP MSS options on SYN packets, optionally clamping to path MTU.

## Important APIs/Data Structures
It consumes `struct xt_tcpmss_info`; `XT_TCPMSS_CLAMP_PMTU` triggers route/MTU based calculation. Packet modification uses TCP option parsing, `skb_ensure_writable()`, `pskb_expand_head()`, checksum replacement helpers, and `nf_route()`.

## Control Flow
Runtime rejects non-initial fragments, makes the skb writable, validates the TCP header, computes the new MSS, and scans options. Existing MSS values are only lowered, never increased. If no MSS option exists and the SYN has no payload, it appends one, expands tailroom if needed, updates TCP data offset, transport checksum, and IPv4 total length or IPv6 payload length. Checkentry requires TCP SYN matching for legacy iptables callers and limits PMTU clamping to forward, output, and postrouting hooks.

## Dependencies
The file depends on x_tables, IPv4/IPv6 headers and routing, TCP helpers, checksum helpers, and `nf_route()` from `utils.c`.

## Integration Points
It registers `TCPMSS` for IPv4 and optional IPv6 with protocol `IPPROTO_TCP`. It integrates with routing to discover reverse MTU for clamp mode.

## Risks
Packet rewriting is complex: option parsing must always progress, checksum updates must match modified bytes, and adding options can change packet length. PMTU discovery can fail or produce invalid MTUs, causing drops. nft compatibility bypasses legacy SYN-match enforcement.

## Test/Build Signals
Build with IPv6 and route support. Test existing MSS lowering, no-increase behavior, MSS insertion, payload-present no-insert behavior, PMTU clamp, fragments, malformed TCP headers/options, IPv4/IPv6 length and checksum updates, and legacy checkentry SYN requirements.
