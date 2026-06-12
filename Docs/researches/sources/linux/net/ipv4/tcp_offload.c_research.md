# Research: sources/linux/net/ipv4/tcp_offload.c

## Purpose

`tcp_offload.c` implements TCPv4 segmentation offload and receive offload support. It provides GSO segmentation for outbound TCPv4 skbs, GRO aggregation and completion for inbound TCPv4 packets, checksum correction for fraglist/list segmentation, timestamp propagation across GSO segments, and registration of TCPv4 offload callbacks with the IPv4 protocol offload table.

## Important APIs and Data Structures

- `tcp4_gso_segment()` is the IPv4 TCP GSO entry point registered in `net_offload`.
- `tcp_gso_segment()` is the generic TCP segmentation routine exported from this file for TCP GSO handling after protocol-specific validation/checksum setup.
- `tcp_gro_lookup()` finds an existing GRO candidate with matching TCP ports and same-flow metadata.
- `tcp_gro_receive()` performs TCP-level GRO merge eligibility checks and aggregation.
- `tcp_gro_complete()` finalizes a GRO skb into a GSO-ready skb and is exported.
- `tcp4_gro_receive()` validates checksum, pulls TCP header, decides fraglist GRO eligibility, and delegates to `tcp_gro_receive()`.
- `tcp4_gro_complete()` finalizes IPv4 TCP GRO, sets TCPv4 GSO type/checksum state, and handles fraglist GRO completion.
- `tcpv4_offload_init()` registers TCPv4 offload callbacks in `net_hotdata.tcpv4_offload`.

## Control Flow

Outbound segmentation starts in `tcp4_gso_segment()`. It verifies `SKB_GSO_TCPV4`, ensures a TCP header is pullable, and handles `SKB_GSO_FRAGLIST`. For eligible fraglist GSO, it calls `__tcp4_gso_segment_list()`, which uses `skb_segment_list()` and then `__tcpv4_gso_segment_list_csum()` to normalize per-segment IPv4 addresses and TCP ports/checksums when they differ from the first segment. If fraglist cannot be used, checksum mode is reset. For non-partial checksums, `tcp4_gso_segment()` rebuilds the TCP pseudo-header checksum with `__tcp_v4_send_check()` before calling `tcp_gso_segment()`.

`tcp_gso_segment()` validates TCP data offset, checksum-start location, and header pullability. If the skb is already acceptable for hardware GSO, it updates `gso_segs` and returns `NULL` to keep the skb unsegmented. Otherwise it records destructor and out-of-order metadata, clears `ooo_okay` on non-first segments, calls `skb_segment()`, restores first-segment `ooo_okay`, adjusts MSS for partial/fraglist GSO, computes checksum deltas, optionally propagates a transmit timestamp key to the segment covering that sequence range, and iterates segments. All but the last segment have FIN/PSH cleared, sequence numbers advanced, CWR handled for AccECN, checksums reset or completed, and TCP Small Queues destructor accounting transferred so the TCP completion callback is associated with the final segment.

Inbound GRO begins with `tcp4_gro_receive()`. If the skb is not already being flushed, it validates the TCP checksum using the IPv4 pseudo-header helper. It then pulls the TCP header, marks fraglist GRO eligibility via `tcp4_check_fraglist_gro()`, and calls `tcp_gro_receive()`. The fraglist check looks for an existing matching GRO skb; if none exists and the device supports fraglist GRO, it performs an established-socket lookup and marks fraglist mode for packets that do not belong to a local established socket.

`tcp_gro_receive()` looks up a same-flow candidate by TCP source/destination ports, compares TCP flags, ACK sequence, options, network-layer flush state, MSS/GSO size, sequence adjacency, and decrypted state. Fraglist GRO has additional checks for flags, checksum state, csum level, and max count. Non-fraglist GRO calls `skb_gro_receive()` and propagates FIN/PSH into the aggregate header. Final flush rules force a flush when the segment is shorter than MSS or carries URG, PSH, RST, SYN, or FIN.

GRO completion uses `tcp4_gro_complete()`. Fraglist GRO sets `SKB_GSO_FRAGLIST | SKB_GSO_TCPV4`, copies segment count, marks checksum unnecessary, and returns. Normal GRO writes the TCPv4 pseudo-header checksum, sets `SKB_GSO_TCPV4` and fixed-ID flags derived from GRO metadata, then calls `tcp_gro_complete()`. The generic completion sets checksum start/offset, `CHECKSUM_PARTIAL`, GSO segment count, inner transport header for encapsulation, and `SKB_GSO_TCP_ACCECN` when CWR is present.

Initialization in `tcpv4_offload_init()` fills `net_hotdata.tcpv4_offload.callbacks` with the TCPv4 GSO/GRO functions and registers them for `IPPROTO_TCP` via `inet_add_offload()`.

## Dependencies

This file depends on skbuff GSO/GRO primitives, IPv4/TCP header helpers, checksum update helpers, network device feature flags, established socket lookup, NAPI GRO control blocks, TCP Small Queues destructor behavior (`tcp_wfree`), AccECN GSO flags, and the IPv4 protocol offload registry.

## Integration Points

- Registered as the IPv4 TCP offload provider through `tcpv4_offload_init()` and `inet_add_offload(..., IPPROTO_TCP)`.
- Called by transmit GSO paths to split TCPv4 skbs or leave them for hardware offload.
- Called by receive GRO paths to aggregate TCPv4 packets before delivery.
- Exports `tcp_gro_complete()` for shared GRO completion use.
- Uses `__inet_lookup_established()` to choose fraglist GRO behavior based on whether a packet belongs to a local established socket.

## Risks

- Checksum correctness is central. Address/port rewriting in fraglist segmentation and pseudo-header setup must stay synchronized with skb checksum state.
- GSO destructor transfer affects TCP Small Queues accounting; incorrect `sk_wmem_alloc` adjustment can break pacing/backpressure or trigger refcount warnings.
- GRO merge predicates must remain strict. Merging packets with mismatched options, flags, ACKs, sequence adjacency, encryption/decryption state, or checksum levels can corrupt the TCP stream.
- Timestamp propagation selects one segment based on sequence range; off-by-one sequence handling can place hardware/software timestamp metadata on the wrong skb.
- Fraglist GRO depends on device features and established-socket lookup. Misclassification can change memory layout and later segmentation behavior.

## Test and Build Signals

- Build should cover normal GSO/GRO, `SKB_GSO_FRAGLIST`, encapsulation, and AccECN flag support.
- Runtime tests should include TCP throughput with software GSO, hardware-GSO-capable devices, GRO aggregation, fraglist GRO-capable devices, checksum-offload disabled paths, TCP timestamping on GSO skbs, and encrypted/decrypted skb comparison cases.
- Diagnostic signals include absence of checksum errors, correct `gso_segs` counts, stable TSQ behavior under GSO, no `WARN_ON_ONCE` from negative destructor accounting, and packet captures showing correct TCP sequence/checksum/FIN/PSH/CWR handling across segments.
