# Research: sources/linux/drivers/net/wireless/ath/ath11k/rx_desc.h

## Purpose

`rx_desc.h` is a hardware-facing descriptor contract for ath11k receive paths. It defines packed C layouts, bit masks, and enums used to interpret RX attention, MPDU start/end, MSDU start/end, and complete HAL RX descriptor records for multiple chip families.

## Important APIs/Data Structures

- RX classification enums describe RXPCU filter reason, software frame group ID, decapsulation format, decrypt status, packet type, guard interval, receive bandwidth, reception type, and RXDMA destination ring.
- `struct rx_attention` exposes common MPDU status fields, PPDU ID, decrypt status, parser errors, checksum failures, and `MSDU_DONE`.
- `struct rx_mpdu_start_ipq8074`, `struct rx_mpdu_start_qcn9074`, and `struct rx_mpdu_start_wcn6855` encode per-family MPDU start metadata including AST peer IDs, frame-control validity, PN values, REO queue information, TID, key ID, decap type, and address/header fields.
- `struct rx_msdu_start_*` layouts describe per-MSDU packet length, L3/L4 offsets, protocol detection, RSSI/rate metadata, Toeplitz hash values, timestamps, and VLAN tag fields.
- `struct rx_msdu_end_*` layouts carry checksums, first/last MSDU flags, parser and flow errors, TCP state, offsets, classification metadata, peer IDs, and family-specific aggregation fields.
- `struct rx_mpdu_end` is a compact MPDU completion/error descriptor.
- `struct hal_rx_desc_ipq8074`, `struct hal_rx_desc_qcn9074`, `struct hal_rx_desc_wcn6855`, and wrapper `struct hal_rx_desc` assemble the TLV-tagged receive descriptor and flexible payload.

## Control Flow

This header has no executable control flow. Its practical flow is descriptor decode order: MSDU end, RX attention, MSDU start, MPDU start, MPDU end, header status, then payload. Consumers choose the correct union member based on hardware revision and use the masks with little-endian fields to extract specific descriptor properties.

## Dependencies

The file depends on kernel bit helpers such as `BIT()` and `GENMASK()`, endian types such as `__le16` and `__le32`, packed struct layout, and `ETH_ALEN`. It also references enum namespaces defined elsewhere, such as HAL encryption type and HAL RX REO destination identifiers, but does not include those declarations directly.

## Integration Points

The structures are intended for HAL/data-path RX code that receives DMA-filled descriptors. Integration hinges on exact byte layout and tag ordering, including padding constants that keep TLVs from spanning hardware alignment boundaries. The final `hal_rx_desc` union allows shared code to carry one descriptor type while later selecting the per-device format.

## Risks

The main risk is ABI drift with firmware or silicon descriptor layouts: a shifted mask or misplaced field can silently corrupt packet metadata. The per-family structures look similar but not identical, so using the wrong family layout can misread first/last MSDU state, VLAN fields, peer IDs, or checksum information. Some comments include hardware semantics rather than compile-time guarantees, so behavioral validation must come from RX traffic and hardware tests.

## Test/Build Signals

Build signals include successful compilation of RX data-path users with packed layout and mask definitions. Runtime signals include correct RX packet delivery, valid checksum/decryption status handling, monitor/radiotap metadata consistency, and absence of descriptor parsing warnings in RX paths. Hardware coverage should include IPQ8074, QCN9074, and WCN6855-family descriptors because each has a distinct packed layout.
