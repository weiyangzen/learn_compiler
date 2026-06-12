# Research: sources/linux/include/net/gso.h

## Purpose
Defines Generic Segmentation Offload control block state and helpers for tunnel-aware segmentation, checksum preparation, and skb error unwinding.

## Important APIs/Data Structures
`struct skb_gso_cb` is stored inside `skb->cb` at `SKB_GSO_CB_OFFSET` and tracks MAC/data offsets, encapsulation level, checksum accumulator, and checksum start. APIs include `gso_pskb_expand_head()`, `gso_reset_checksum()`, `gso_make_checksum()`, `__skb_gso_segment()`, `skb_gso_segment()`, Ethernet/MAC segmentation functions, validation helpers, and `skb_gso_error_unwind()`.

## Control Flow
Segmentation code records outer header offsets, expands headroom when needed while adjusting `mac_offset`, computes segment checksums from transport header to saved checksum start, and calls protocol segmentation entry points. On failure, `skb_gso_error_unwind()` restores protocol, encapsulation, header offsets, and MAC length.

## Dependencies
Depends on skb definitions and netdev feature types.

## Integration Points
Used by transmit paths, tunnel segmentation, GRE/UDP tunnel GSO, Ethernet/MAC protocol offloads, and MTU validation.

## Risks
The GSO control block shares `skb->cb`; users must respect the fixed offset. Remote checksum offload intentionally skips checksum reset. Header offset restoration must match the amount pulled during segmentation or later stack code sees corrupted headers.

## Test/Build Signals
Signals include TSO/GSO over tunnels, checksum correctness on generated segments, MTU validation failures, skb head expansion with preserved offsets, and clean unwind after segmentation errors.
