# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_gso.c

## Purpose

`bnxt_gso.c` implements software UDP segmentation offload for `bnxt` devices that do not support hardware UDP GSO. It takes one UDP GSO skb, builds per-segment headers in a driver-owned inline DMA buffer, maps payload chunks with the kernel TSO helper, emits normal TX descriptors for each resulting packet, and rings the TX doorbell.

## Important APIs/Data Structures

- `bnxt_sw_gso_lhint()` maps total packet length to Broadcom TX length-hint flags.
- `bnxt_sw_udp_gso_xmit()` is the exported transmit path for software UDP GSO.
- It uses kernel TSO helpers: `tso_start()`, `tso_build_hdr()`, `tso_dma_map_init()`, `tso_dma_map_count()`, `tso_dma_map_next()`, and `tso_dma_map_completion_save()`.
- TX state comes from `struct bnxt_tx_ring_info`: descriptor ring, software buffer ring, `tx_prod`, inline header buffer/DMA address, and inline producer.
- Completion metadata is stored in `struct bnxt_sw_tx_bd`, including skb ownership, fragment count, DMA unmap data, and `is_sw_gso` markers.

## Control Flow

`bnxt_sw_udp_gso_xmit()` computes header length, MSS, payload length, and segment count. It rejects single-segment input, checks descriptor availability, then checks inline header slot availability independently because descriptor backpressure cannot protect the inline buffer. After DMA map initialization, it computes CFA action, optional VLAN metadata, and checksum flags.

For each segment, it selects an inline header slot, builds a segment header, clears UDP and IPv4 checksum fields for hardware recomputation, syncs the header DMA region, counts payload descriptors, fills a long TX BD plus extension BD, and walks mapped payload chunks into additional descriptors. DMA unmap ownership is assigned to the last descriptor that touches each mapped region, while the final segment stores completion state so TX cleanup can release the original skb/map state. After all segments, it advances the inline producer and TX producer, accounts queue bytes, performs a write memory barrier, rings the doorbell, and possibly stops the queue if descriptors are low. Error/drop paths free the skb and increment TX drop stats but return `NETDEV_TX_OK` except for backpressure cases that return `NETDEV_TX_BUSY`.

## Dependencies

This file depends on Linux PCI DMA, netdevice queues, skb, IPv4/IPv6/UDP headers, TSO helpers, and HWRM TX descriptor definitions from `linux/bnxt/hsi.h`. Local dependencies include `bnxt.h` for TX ring helpers and `bnxt_gso.h` for segment/descriptor limits and inline slot accounting.

## Integration Points

The main driver TX path calls `bnxt_sw_udp_gso_xmit()` when `NETIF_F_GSO_UDP_L4` traffic must be segmented in software. `bnxt_gso.h` and `bnxt_ethtool.c` enforce minimum TX ring sizing so this function has enough descriptors. TX completion code must understand `BNXT_SW_GSO_MID`/`BNXT_SW_GSO_LAST`, inline slot consumers, and saved TSO completion state.

## Risks

Descriptor budgeting must stay synchronized with `BNXT_SW_USO_MAX_DESCS`; underestimation risks TX ring overwrite. Inline header slots are a separate resource and must be consumed/reclaimed exactly once. DMA unmap deferral to the last descriptor touching a region depends on in-order completions. Checksum field clearing is protocol-sensitive, especially IPv6 where no IP header checksum exists. Drop behavior frees the skb and reports success, so callers must not retry after non-busy errors.

## Test/Build Signals

Build signals include successful compilation with kernel TSO helpers. Runtime tests should send UDP GSO traffic through a device without hardware USO, exercise VLAN and IPv4/IPv6 packets, run under low TX descriptor pressure, and verify no DMA mapping leaks or skb leaks. Queue stop/wake behavior and TX completion reclamation are important stress signals.
