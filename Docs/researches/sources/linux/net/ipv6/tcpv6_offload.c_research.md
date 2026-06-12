# Research: sources/linux/net/ipv6/tcpv6_offload.c

## Purpose

`tcpv6_offload.c` registers TCPv6 GSO and GRO offload callbacks. It validates and completes TCPv6 GRO packets, supports fraglist GRO/GSO where possible, repairs checksums across segmented fraglists, and installs the offload handler for IPPROTO_TCP in the IPv6 offload table.

## Important APIs/Data Structures

- `tcp6_gro_receive()` validates GRO checksums with `ip6_gro_compute_pseudo()`, pulls the TCP header, optionally detects fraglist eligibility, and delegates to `tcp_gro_receive()`.
- `tcp6_gro_complete()` completes merged GRO skb metadata, sets `SKB_GSO_TCPV6`, initializes checksum state, and handles fraglist completion.
- `tcp6_check_fraglist_gro()` decides whether GRO fraglist mode is usable by checking for an established socket matching the flow.
- `tcp6_gso_segment()` validates `SKB_GSO_TCPV6`, handles fraglist segmentation, ensures partial checksum state, and delegates common segmentation to `tcp_gso_segment()`.
- `__tcpv6_gso_segment_list_csum()` and `__tcpv6_gso_segment_csum()` adjust TCP checksums when list segments need source/destination address or port normalization.
- `tcpv6_offload_init()` stores callbacks in `net_hotdata.tcpv6_offload` and registers them with `inet6_add_offload()`.

## Control Flow

GRO receive first skips checksum verification only when the skb is already marked for flush. Otherwise it validates the TCP checksum against the IPv6 pseudoheader, pulls the TCP header, checks fraglist GRO support, and passes the packet to TCP GRO. GRO completion chooses between fraglist and normal completion: fraglist sets `SKB_GSO_FRAGLIST | SKB_GSO_TCPV6`, stores segment count, and marks checksum unnecessary; normal completion writes the complement pseudoheader checksum and calls `tcp_gro_complete()`.

GSO segmentation rejects skbs not marked TCPv6 or without enough TCP header. Fraglist GSO can use `skb_segment_list()` when payload length matches gso size and the skb is not dodgy; otherwise checksum state is reset. If the skb lacks `CHECKSUM_PARTIAL`, the code initializes a TCPv6 pseudoheader checksum with `__tcp_v6_send_check()` before invoking common TCP segmentation.

When list segmentation returns multiple skbs whose first segment differs in addresses or ports from following segments, checksum replacement helpers update each later segment to match the first segment's tuple.

## Dependencies

The file depends on generic GRO/GSO helpers, IPv6 pseudoheader checksum helpers, TCP offload helpers, inet6 established lookup, NAPI GRO metadata, skb fraglist support, `net_hotdata`, and the IPv6 offload registration API.

## Integration Points

`tcpv6_offload_init()` is called during IPv6/TCP offload setup to register TCP callbacks for IPPROTO_TCP. NIC and software GRO paths call `tcp6_gro_receive()` and `tcp6_gro_complete()`. Software GSO and tunnel/offload paths call `tcp6_gso_segment()` for TCPv6 skbs.

## Risks

Fraglist paths are constrained by socket lookup and exact payload sizing; wrong eligibility can produce packets the stack cannot later segment correctly. Checksum replacement must update IPv6 addresses and ports consistently across every segment. `skb->ip_summed` transitions from non-partial to partial must rebuild the pseudoheader checksum before common TCP segmentation. Header offset use must respect encapsulated GRO state.

## Test/Build Signals

Build with IPv6 enabled and with fraglist/GSO features. Runtime signals include TCPv6 GRO aggregation, GRO flush on bad checksum or short header, fraglist GRO with and without an established socket, GSO segmentation of normal and fraglist TCPv6 skbs, checksum validation after segmentation, and registration failure/success from `inet6_add_offload()`.
