# Research: sources/linux/net/ipv6/udp_offload.c

## Purpose
Provides UDPv6 GSO/UFO segmentation and GRO aggregation callbacks for IPv6 UDP traffic, then registers those callbacks as the IPv6 UDP offload implementation.

## Important APIs/Data Structures
- `udp6_ufo_fragment()` segments UDPv6 GSO packets, handling UDP tunnels, UDP L4 GSO, and legacy UFO via IPv6 fragment header insertion.
- `udp6_gro_receive()` validates/checksums UDPv6 GRO input and optionally locates encapsulation sockets.
- `udp6_gro_complete()` finalizes GRO packets, including fraglist-based UDP L4 GSO metadata.
- `udp6_gro_lookup_skb()` resolves tunnel or regular UDP sockets for GRO encapsulation handling.
- `udpv6_offload_init()` and `udpv6_offload_exit()` register and unregister `net_hotdata.udpv6_offload` for `IPPROTO_UDP`.

## Control Flow
On transmit segmentation, encapsulated UDP tunnel GSO goes to `skb_udp_tunnel_segment()`, UDP L4 GSO goes to `__udp_gso_segment()`, and legacy UFO validates MSS/length, computes the full UDP checksum, creates headroom for an IPv6 fragment header, rewrites the previous-header byte, shifts the unfragmentable header, fills a `frag_hdr`, and calls `skb_segment()`. On receive aggregation, GRO validates the UDP checksum unless the skb is already forced to flush, optionally looks up a UDP tunnel socket through the static encapsulation key, and delegates aggregation to `udp_gro_receive()`. Completion fills checksum pseudo-header state or fraglist GSO metadata and calls the shared UDP GRO completion helper.

## Dependencies
Depends on skb GSO/GRO infrastructure, IPv6 checksum helpers, IPv6 offload registration, UDP core GRO helpers, UDP tunnel segmentation, and `inet6_offloads`. It includes local `ip6_offload.h` for IPv6 offload glue.

## Integration Points
The registered `net_offload` callbacks are used by the IPv6 offload path for UDP packets. GRO lookup calls back into `__udp6_lib_lookup()` from `udp.c` and recognizes the global UDP tunnel socket. The encapsulation static key shared with UDP receive determines whether socket lookup is worth doing.

## Risks
Fragment header insertion mutates header offsets and moves the packet header in place, so headroom, `mac_offset`, and previous-header bookkeeping must be exact. Legacy UFO checksum completion is required because hardware cannot checksum multiple IPv6 fragments as one UDP packet. GRO checksum conversion must preserve zero-checksum semantics and avoid aggregating packets that should flush. Tunnel and non-tunnel GSO types are deliberately separated; mixing them can produce invalid segmentation.

## Test/Build Signals
Build signal is successful IPv6 networking with offload support. Runtime signals include UDPv6 GSO, UDP tunnel GSO, GRO aggregation for UDPv6, fraglist GRO output, and exercising `udpv6_offload_init()`/`udpv6_offload_exit()` during IPv6 stack setup and teardown.
