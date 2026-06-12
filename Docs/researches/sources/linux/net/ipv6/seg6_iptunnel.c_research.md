# Research: sources/linux/net/ipv6/seg6_iptunnel.c

## Purpose

`seg6_iptunnel.c` implements SRv6 lightweight tunnel encapsulation for route-attached Segment Routing Headers. It supports inline SRH insertion, IPv6-in-IPv6 or IPv4-in-IPv6 encapsulation, layer-2 Ethernet-in-IPv6 encapsulation, and reduced-encapsulation variants. It parses and validates route encap state, rewrites skbs, chooses tunnel source addresses, optionally computes SRH HMACs, caches post-encapsulation routes, and integrates lwtunnel processing with netfilter.

This is the packet transformation backend registered by the SRv6 core in `seg6.c`.

## Important APIs and Data Structures

- `struct seg6_lwt` is the lwtunnel private state. It contains separate input and output `dst_cache` objects, a per-route tunnel source address, and flexible `struct seg6_iptunnel_encap` data.
- `struct seg6_iptunnel_encap` is the configured route encap object; it includes the SRv6 mode and an SRH pointer.
- `seg6_iptunnel_policy` accepts binary `SEG6_IPTUNNEL_SRH` and exact-length `SEG6_IPTUNNEL_SRC` attributes.
- `seg6_lwt_headroom()` computes required route headroom from mode and SRH length.
- `set_tun_src()` chooses outer IPv6 source in priority order: per-route source, per-netns source, dynamic source selection.
- `__seg6_do_srh_encap()`, `seg6_do_srh_encap_red()`, and `__seg6_do_srh_inline()` implement the major packet rewrite modes.
- `seg6_do_srh()` dispatches by `SEG6_IPTUN_MODE_*`.
- `seg6_input()` / `seg6_output()` are lwtunnel callbacks, with netfilter-aware wrappers and core routing logic.
- `seg6_build_state()`, `seg6_destroy_state()`, `seg6_fill_encap_info()`, `seg6_encap_nlsize()`, and `seg6_encap_cmp()` implement route state lifecycle and netlink dump/compare.
- `seg6_iptunnel_init()` and `seg6_iptunnel_exit()` register and unregister `LWTUNNEL_ENCAP_SEG6`.

## Control Flow

Route state construction begins in `seg6_build_state()`. It accepts AF_INET and AF_INET6 routes, parses nested attributes, requires an SRH encap blob, checks that the blob includes the encap header, SRH, and at least one segment, validates the mode, rejects route-specific tunnel source for inline mode, validates the SRH through `seg6_validate_srh(..., reduced = false)`, allocates lwtunnel state, initializes input and output dst caches, copies the encap data, validates optional `SEG6_IPTUNNEL_SRC`, sets redirect flags, computes headroom, and returns the state.

Packet transformation is centralized in `seg6_do_srh()`. Inline mode requires an IPv6 skb and calls `__seg6_do_srh_inline()`, which inserts an SRH after the existing IPv6 header, preserves the old header, stores the old destination into `segments[0]`, changes the packet destination to the active segment, optionally pushes an HMAC, and updates payload length/checksum.

Encap and encap-red modes first handle tunnel offloads, accept IPv4 or IPv6 inner packets, choose the inner protocol (`IPPROTO_IPIP` or `IPPROTO_IPV6`), and call either full encapsulation or reduced encapsulation. Full encapsulation pushes an outer IPv6 header plus SRH, inherits traffic class/hop-limit for IPv6 inner packets, chooses or hashes a flow label, sets outer destination to the first segment, selects the tunnel source, optionally computes HMAC, and marks skb inner headers/protocol.

Reduced encapsulation removes the first segment from the SRH when possible because the outer IPv6 destination already carries it. If there is only one segment and no HMAC, it can skip the SRH entirely and set the outer `nexthdr` directly to the inner protocol. If TLVs or HMAC require the SRH to remain, it copies a reduced segment list and TLV region, decrements `first_segment`, adjusts `hdrlen`, and computes HMAC if needed.

Layer-2 encap modes require a valid MAC header, expand headroom for the MAC header, push the L2 header into the payload, then use full or reduced IPv6 encapsulation with `IPPROTO_ETHERNET`.

After rewriting, `seg6_do_srh()` resets the transport header to the outer IPv6 payload start and clears conntrack state with `nf_reset_ct()`.

`seg6_output_core()` and `seg6_input_core()` wrap transformation with route cache handling. Both retrieve cached dsts under bottom-half protection, transform the skb, resolve a new route on cache miss (`ip6_route_output()` for output or `ip6_route_input()` for input), avoid caching lwtstate loops, adjust link-layer headroom, swap skb dsts, and call `dst_output()` or `dst_input()`. When lwtunnel netfilter hooks are enabled, post-routing and local-out hooks are inserted around the core processing.

## Dependencies

The file depends on IPv6 routing and packet helpers (`net/ip6_route.h`, `net/ip6_fib.h`, `net/addrconf.h`, `net/route.h`), lwtunnel core, `dst_cache`, tunnel offload helpers, netfilter lwtunnel hooks, SRv6 core headers (`net/seg6.h`, `linux/seg6.h`, `linux/seg6_iptunnel.h`), and optional HMAC support through `net/seg6_hmac.h`.

It calls `seg6_validate_srh()` from `seg6.c`, `seg6_push_hmac()` from `seg6_hmac.c` when configured, and IPv6 route APIs from `route.c` for re-routing transformed packets.

## Integration Points

- Lwtunnel route encap: registers `seg6_iptun_ops` for `LWTUNNEL_ENCAP_SEG6`.
- Userspace route configuration: consumes and dumps `SEG6_IPTUNNEL_SRH` and `SEG6_IPTUNNEL_SRC` attributes.
- SRv6 per-net state: reads `seg6_pernet(net)->tun_src` when a route does not carry a tunnel source.
- IPv6 routing: transformed packets are re-routed with `ip6_route_output()` or `ip6_route_input()` and then passed to dst input/output.
- Netfilter: when `nf_hooks_lwtunnel_enabled` is active, the file invokes IPv4/IPv6 post-routing hooks before transformation core and IPv6 local-out hooks after route replacement.
- HMAC: full and reduced encapsulation paths compute HMACs after source selection because the source address is part of the HMAC input.

## Risks

- The file performs complex skb surgery: head expansion, push/pull, MAC header rebuild, checksum updates, inner header setup, payload length updates, and protocol changes. Missing one adjustment can corrupt packets.
- Reduced mode has special cases where the SRH is skipped entirely. Future use of SRH flags, tag, or TLVs must revisit the `skip_srh` decision.
- HMAC calculation depends on the final outer source address and final SRH layout. Moving source selection or HMAC calls can invalidate generated HMACs.
- Route cache loop avoidance relies on lwtstate pointer comparisons. Changes to lwtunnel sharing or cloning could affect this protection.
- Inline mode rejects non-IPv6 packets, while encap modes support IPv4 and IPv6, and L2 modes require a MAC header. Tests must cover mode/protocol combinations.
- Netfilter hook integration changes execution order and return paths when enabled; both hook-enabled and hook-disabled cases need coverage.
- Per-route tunnel source validation rejects unspecified, multicast, and loopback addresses. Relaxing those checks can produce invalid outer IPv6 packets.

## Test/Build Signals

- Build coverage should include `CONFIG_IPV6_SEG6_LWTUNNEL`, optional `CONFIG_IPV6_SEG6_HMAC`, and netfilter lwtunnel hook support.
- Netlink state tests should cover missing SRH, undersized encap blob, invalid mode, inline plus tunnel-source rejection, invalid tunnel-source addresses, SRH validation failure, dump size, and compare behavior.
- Packet rewrite tests should cover inline, encap, encap-red with SRH present, encap-red with SRH skipped, L2 encap, L2 encap-red, IPv4 inner, IPv6 inner, and unsupported skb protocols.
- Header tests should verify outer destination selection, source selection priority, flowlabel policy behavior, hop-limit/traffic-class inheritance, payload length, `nexthdr`, transport header, inner protocol metadata, and conntrack reset.
- HMAC tests should verify full and reduced modes with HMAC TLVs and failure propagation when no matching key exists.
- Route/cache tests should exercise input and output cache hits/misses, route errors, lwt loop avoidance, link-layer headroom expansion, skb drop behavior, and netfilter hook-enabled paths.
