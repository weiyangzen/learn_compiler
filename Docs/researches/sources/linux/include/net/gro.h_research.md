# Research: sources/linux/include/net/gro.h

## Purpose
Defines Generic Receive Offload callback state, checksum helpers, recursion guards, protocol GRO entry points, flush logic, and batching helpers.

## Important APIs/Data Structures
`struct napi_gro_cb` overlays `skb->cb` with frag, offset, checksum, encapsulation, recursion, and network offset state. Key helpers include `skb_gro_offset()`, header fast/slow accessors, checksum validation/conversion macros, remote checksum helpers, GRO receive callback wrappers, `gro_normal_one()`, `gro_flush()`, `gro_init()`, `gro_cleanup()`, and protocol declarations for IPv4, IPv6, UDP, and TCP header pulling.

## Control Flow
GRO receive callbacks advance `data_offset`, validate or convert checksums, compare network headers for flush decisions, and merge skbs through `skb_gro_receive()` or list-based variants. Recursion counters prevent excessive nested tunnel GRO. Normal packets are batched on `gro_node->rx_list` until the configured batch threshold triggers list delivery.

## Dependencies
Includes indirect call wrappers, IP/IPv6 headers, `net/ip6_checksum.h`, skb support, UDP helpers, and `net/hotdata.h`.

## Integration Points
Used by NAPI receive paths, protocol offload tables, UDP tunnel GRO, GRE/FOU/GUE users, TCP/UDP GRO, XFRM offload, and L3 master device ingress ifindex derivation.

## Risks
`skb->cb` ownership is strict; GRO users must preserve `napi_gro_cb` layout. Recursion limit violations force flush. Checksum conversion and remote checksum cleanup mutate packet bytes and must be undone on failure paths. Header access must account for fragmented skbs.

## Test/Build Signals
Signals include GRO aggregation for TCP/UDP IPv4/IPv6, tunnel GRO recursion cases, CHECKSUM_COMPLETE/UNNECESSARY behavior, remote checksum offload cleanup, normal-list batching, and no malformed merged packets under fragmented skb heads.
