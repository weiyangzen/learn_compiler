# Research: sources/linux/net/ipv4/gre_offload.c

## Purpose
`gre_offload.c` implements IPv4 and optional IPv6 GSO/GRO offload callbacks for GRE packets. It lets the stack segment encapsulated GRE traffic and aggregate received GRE packets when the GRE flags and inner protocol are compatible.

## Important APIs and Data Structures
- `gre_gso_segment(struct sk_buff *skb, netdev_features_t features)` segments encapsulated GRE GSO packets.
- `gre_gro_receive(struct list_head *head, struct sk_buff *skb)` parses GRE headers and delegates GRO aggregation to the inner protocol.
- `gre_gro_complete(struct sk_buff *skb, int nhoff)` finalizes GRO state and inner header offsets.
- `static const struct net_offload gre_offload` registers those callbacks.
- `gre_offload_init()` registers the offload for `IPPROTO_GRE` with `inet_add_offload()` and, when IPv6 is enabled, `inet6_add_offload()`.

## Control Flow
GSO starts by validating that the skb is encapsulated and that the tunnel header length reaches a GRE base header. It temporarily transforms the skb view to the inner packet, filters hardware features through `hw_enc_features`, segments the inner packet with `skb_mac_gso_segment()`, then pushes the original outer headers back onto each segment. If GRE checksum is required, it either computes the checksum in software or sets partial checksum metadata for hardware offload, with special adjustment for GSO partial.

GRO receive rejects nested encapsulation marked by `encap_mark`, supports only GRE version 0 with key and checksum flags, rejects checksum GRO when FOU/GUE has displaced the GRE header, locates the inner packet offload by GRE protocol, verifies enough header bytes, optionally validates checksum, compares existing flows by GRE flags, protocol, and key, pulls GRE bytes, adjusts receive checksum, and delegates to the inner protocol GRO callback.

GRO complete marks the skb as GRE encapsulated GSO, computes GRE header length from key/checksum flags, calls the inner protocol complete callback if registered, and sets the inner MAC header to the post-GRE position.

## Dependencies
- `net_offload` registration from IPv4 and IPv6 offload tables.
- GRE flag/header definitions from `<net/gre.h>`.
- GRO/GSO helpers from `<net/gro.h>` and `<net/gso.h>`.
- skb encapsulation metadata, checksum metadata, and inner header offsets.
- Optional IPv6 offload registration under `CONFIG_IPV6`.

## Integration Points
- Complements `gre_demux.c`: demux handles protocol receive dispatch, while this file handles segmentation and aggregation offload.
- Inner protocols are discovered through `gro_find_receive_by_type()` and `gro_find_complete_by_type()`.
- FOU/GUE integration is visible through `NAPI_GRO_CB(skb)->is_fou`, which disables GRE checksum GRO because the UDP encapsulation makes GRE header tracking ambiguous.
- Device hardware feature negotiation uses `skb->dev->hw_enc_features` and `NETIF_F_HW_CSUM`.

## Risks
- Header offset restoration during GSO is delicate; failed segmentation must unwind via `skb_gso_error_unwind()` with the original protocol, tunnel length, MAC offset, and MAC length.
- GRE sequence flag is intentionally unsupported for GRO because a GRO packet may later require GSO support that cannot handle sequence semantics here.
- Checksum behavior changes based on GSO partial, IPsec presence, and hardware checksum support; regressions can produce corrupted GRE checksums.
- GRO flow comparison must include all fields that distinguish tunnel flows. Missing a field could aggregate unrelated tunnel packets.

## Test and Build Signals
- Build should cover IPv4-only and IPv4+IPv6 configurations.
- GSO tests should segment GRE with no checksum, GRE checksum, GSO partial, hardware checksum, and IPsec-protected destinations.
- GRO tests should verify aggregation for matching flags/protocol/key, flushing for mismatches, rejection of unsupported flags, and FOU/GUE checksum rejection.
- Completion tests should validate `SKB_GSO_GRE`, inner MAC header offset, and inner protocol completion results.
