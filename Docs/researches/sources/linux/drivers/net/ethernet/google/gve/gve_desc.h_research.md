# Research: sources/linux/drivers/net/ethernet/google/gve/gve_desc.h

## Purpose

This header defines the legacy GQI transmit and receive descriptor wire formats and related bit helpers for the Google virtual Ethernet driver. It is the shared contract between the GQI datapath implementation and the device for packet descriptors, metadata descriptors, segment descriptors, receive descriptors, receive data slots, interrupt doorbell bits, RSS decisions, and receive sequence tracking.

## Important APIs and Data Structures

- `struct gve_tx_pkt_desc`: first transmit descriptor for a packet, carrying descriptor type/flags, checksum offsets, descriptor count, packet length, first segment length, and segment address.
- `struct gve_tx_mtd_desc`: metadata descriptor for path hash/state data.
- `struct gve_tx_seg_desc`: additional segment descriptor, also used for TSO metadata such as L3 offset and MSS.
- TX descriptor macros: `GVE_TXD_STD`, `GVE_TXD_TSO`, `GVE_TXD_SEG`, `GVE_TXD_MTD`, `GVE_TXF_L4CSUM`, `GVE_TXF_TSTAMP`, and `GVE_TXSF_IPV6`.
- Metadata macros: `GVE_MTD_SUBTYPE_PATH`, path states, and path hash type encodings.
- `GVE_RX_PAD`: two-byte receive padding used so DMA and L3/L4 headers are aligned.
- `struct gve_rx_desc`: 64-byte receive completion descriptor with RSS hash, MSS, header metadata, checksum, length, and flags/sequence bits.
- `union gve_rx_data_slot`: hardware-visible receive buffer address or QPL offset.
- `GVE_SEQNO`, `GVE_RXF_*`: helpers and flags for GQI receive completion interpretation.
- `GVE_IRQ_ACK`, `GVE_IRQ_MASK`, `GVE_IRQ_EVENT`: legacy IRQ doorbell bit definitions.
- `gve_needs_rss` and `gve_next_seqno`: inline helpers used by the RX path.

## Control Flow

This file contains no standalone runtime flow, but its helpers directly shape GQI datapath loops. TX code writes a packet descriptor first, optional metadata next, and one or more segment descriptors after that, using the type and flag macros defined here. RX code reads `flags_seq`, verifies the sequence number with `GVE_SEQNO`, advances the expected value with `gve_next_seqno`, checks error and continuation flags, and decides whether to set an RSS hash with `gve_needs_rss`.

## Dependencies

The header includes `<linux/build_bug.h>` and relies on Linux endian types and `BIT()`. It uses packed structures and big-endian fields for the GQI descriptor ABI. The address comments define an important dependency on either raw DMA addressing or registered page-list addressing, but the mechanics of those modes live in the queue allocation and datapath C files.

## Integration Points

`gve_tx.c` fills `union gve_tx_desc` fields whose layouts come from these structures. `gve_rx.c` consumes `struct gve_rx_desc` and `union gve_rx_data_slot`, including the two-byte pad, sequence bits, checksum field, RSS hash, and continuation/error flags. `gve_main.c` uses `GVE_IRQ_*` in GQI NAPI interrupt masking and acknowledgement.

## Risks

Descriptor layout is an ABI with hardware, so field order, packing, endian conversion, and size are critical. `struct gve_rx_desc` has a `static_assert` for 64 bytes, but the TX structures depend on compatible union use in other headers. `gve_needs_rss` intentionally suppresses RSS for fragments; changing this would alter receive hash semantics. `GVE_SEQNO` reserves sequence values 1 through 7, so callers must never advance to zero.

## Test and Build Signals

Build checks should validate packed descriptor sizes and endian type use. Runtime signals include successful TX/RX queue operation in GQI mode, no unexpected RX sequence resets, correct checksum offload behavior, RSS hash reporting for IPv4/IPv6 non-fragments, and interrupt rearming using the defined IRQ bits.
