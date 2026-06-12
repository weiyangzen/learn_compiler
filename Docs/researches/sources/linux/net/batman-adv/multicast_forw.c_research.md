# Research: sources/linux/net/batman-adv/multicast_forw.c

## Purpose
`multicast_forw.c` implements native batman-adv multicast packet construction and forwarding. It builds multicast tracker TVLVs containing destination originator MAC addresses, encapsulates multicast payloads, parses incoming tracker TVLVs, groups destinations by next hop, forwards optimized multicast packets, and decides local decapsulation.

## Important APIs and Data Structures
- Tracker iteration macros walk ETH_ALEN-sized destination entries in a multicast tracker TVLV.
- `batadv_mcast_forw_packet_hdrlen()` computes the native multicast header plus tracker TVLV size for a destination count.
- `batadv_mcast_forw_push()` expands skb headroom and prepends destination list, tracker TVLV header, and `batadv_mcast_packet` header.
- `batadv_mcast_forw_tracker_tvlv_handler()` handles received tracker TVLVs.
- `batadv_mcast_forw_mcsend()` sends a locally prepared native multicast packet and consumes the skb.
- Internal helpers collect destinations from TT entries, want-all lists, and router lists, handle BLA gateway suppression, add/remove TVLV padding, and shrink tracker TVLVs after zeroing entries.

## Control Flow
- Encapsulation expands headroom to fit an IPv6-minimum-sized batman-adv multicast packet envelope, resets transport header, pushes estimated padding, pushes destinations from TT and want lists, adjusts padding if actual destination count differs, pushes tracker and generic TVLV headers, then pushes the multicast packet header.
- Destination collection skips BLA backbone gateways, refuses insufficient headroom and `U16_MAX` destination overflow, and pushes originator MACs in reverse by using skb head pushes.
- Receive/forward parsing validates the tracker `num_dests` field against the linearized network-header length, disables checksum offload, then iterates each destination. Local MACs are zeroed and mark the packet for local receive; invalid multicast destination entries are zeroed; routable nonlocal destinations are mapped to next-hop neighbors.
- For each next hop, the code copies the skb, zeroes destinations in the copy that do not use that next hop, zeroes matching destinations in the original to prevent duplicate forwarding, shrinks zeroed tracker entries out of the copy, updates multicast counters, and sends the copy via unicast.
- After forwarding, the function returns `NET_RX_SUCCESS` only when the original tracker contained a local destination; otherwise it returns `NET_RX_DROP` to signal no local decapsulation.

## Dependencies
- Uses originator routing lookup via `batadv_orig_to_router()`, local MAC checks from `main.c`, send helpers, BLA checks, TT global originator lists, RCU list walking, skb headroom/linear data operations, and UAPI multicast/TVLV packet formats.
- Depends on multicast state lists maintained by `multicast.c`.

## Integration Points
- `multicast.c` calls `batadv_mcast_forw_push()` when it selects `BATADV_FORW_MCAST`.
- `mesh-interface.c` calls `batadv_mcast_forw_mcsend()` for locally generated native multicast packets.
- TVLV registration in `multicast.c` routes multicast tracker TVLVs to `batadv_mcast_forw_tracker_tvlv_handler()`.
- Forwarding ultimately uses unicast send paths and originator routing state.

## Risks
- The file performs intricate skb head/tail manipulation with padding and memmove-based scraping; off-by-one or alignment mistakes can corrupt packet headers.
- Tracker TVLV parsing assumes the TVLV area is linearized and that network/transport headers were set by the caller.
- Destination estimates can differ from actual pushed destinations because BLA gateways are skipped; padding adjustment must remain correct for both odd/even transitions.
- Native multicast forwarding mutates the original skb while creating per-next-hop copies; ownership and zeroing order are critical to avoid duplicate delivery or lost destinations.
- Headroom expansion targets a conservative envelope, but changes to packet formats or minimum MTU assumptions can invalidate the calculation.

## Test and Build Signals
- Build signals include packet structure field sizes used in `BUILD_BUG_ON()` and U16 TVLV length checks.
- Runtime tests should cover odd/even destination counts, BLA-skipped destinations, no-local-receive versus local-receive outcomes, multiple destinations sharing one next hop, destinations spread across next hops, zero/multicast invalid destination entries, insufficient headroom, and maximum destination count behavior.
