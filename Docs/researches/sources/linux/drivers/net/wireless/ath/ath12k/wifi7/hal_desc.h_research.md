# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/hal_desc.h

## Purpose

`hal_desc.h` defines the packed hardware descriptor ABI for the Wi-Fi 7 ath12k HAL. It enumerates TLV tags and declares the RX, REO, TCL, CE, WBM, monitor, PPE, and queue-descriptor structures that other HAL files encode into rings or decode from hardware-owned memory.

## Important APIs/Data Structures

- `enum hal_tlv_tag` names a large set of hardware TLV tags, including RX/TX PHY and MAC tags, REO command/status tags, TCL command/status tags, and placeholder/example tags.
- RX descriptor fragments include `struct rx_mpdu_desc`, `struct rx_msdu_desc`, `struct rx_msdu_ext_desc`, `struct hal_reo_dest_ring`, `struct hal_reo_to_ppe_ring`, and `struct hal_reo_entrance_ring`.
- REO command descriptors include `struct hal_reo_cmd_hdr`, `struct hal_reo_get_queue_stats`, `struct hal_reo_get_queue_stats_qcc2072`, `struct hal_reo_flush_queue`, `struct hal_reo_flush_cache`, `struct hal_reo_update_rx_queue`, and `struct hal_reo_unblock_cache`.
- TCL/CE/WBM descriptors include `struct hal_tcl_data_cmd`, `struct hal_tx_msdu_ext_desc`, `struct hal_tcl_gse_cmd`, `struct hal_tcl_status_ring`, `struct hal_ce_srng_src_desc`, `struct hal_ce_srng_dest_desc`, `struct hal_ce_srng_dst_status_desc`, `struct hal_wbm_completion_ring_rx`, `struct hal_wbm_completion_ring_tx`, `struct hal_wbm_release_ring_tx`, `struct hal_wbm_release_ring_rx`, `struct hal_wbm_release_ring_cc_rx`, and `struct hal_wbm_release_ring`.
- REO queue descriptors and status records include `struct hal_desc_header`, `struct hal_rx_msdu_link`, `struct hal_rx_reo_queue_ext`, `struct hal_rx_reo_queue`, `struct hal_rx_reo_queue_1k`, and multiple `*_status` structs for queue stats, flush, unblock, timeout, and threshold events.

## Control Flow

This file is declarative. Its effective flow is in the bit layout: producer code fills packed descriptors with `le32_encode_bits()` and address fields before ringing hardware doorbells; consumer code reads fields with `le32_get_bits()` after hardware posts ring entries. Many structures contain nested `ath12k_buffer_addr` fields so buffer address, software cookie, and return buffer manager move through REO/WBM rings in a uniform format.

## Dependencies

The file includes `../core.h` and uses Linux fixed-width little-endian types, packed struct attributes, `BIT()`, `GENMASK()`, and endian-aware bit helpers through included kernel headers. It depends on common ath12k definitions such as `struct ath12k_buffer_addr` and is consumed by the Wi-Fi 7 HAL C files plus chip-specific descriptor accessors.

## Integration Points

`hal.c` uses CE, WBM, and link descriptor structs to set up copy-engine descriptors and idle-link lists. `hal_rx.c` uses REO command/status and RX link descriptors to build REO commands, parse WBM/REO error releases, and initialize REO queue descriptors. `hal_qcn9274.c` and `hal_qcc2072.c` use the RX descriptor field masks to extract per-packet metadata and expose descriptor offsets through their `hal_ops`.

## Risks

- The structures are packed hardware ABI definitions; field order, endian type, size, or mask changes can break DMA descriptor interpretation.
- The file contains chip variants for some descriptors, such as QCC2072-specific REO queue-stats command/status layouts, so generic code must choose matching TLV encoders and entry sizes.
- `HAL_TCL_DATA_CMD` is marked with a FIXME for its assigned value, which signals a potential mismatch with hardware documentation.
- One mask definition, `HAL_RX_REO_QUEUE_INFO2_MSDU_COUNT`, appears as `(31, 7)` rather than a `GENMASK`, which may be intentional dead code or a latent bug if used.

## Test/Build Signals

Build signals are successful compilation of all descriptor users with no packed-struct or field-name mismatches. Useful runtime signals include correct SRNG entry sizes, valid REO command/status command numbers, successful WBM release parsing, and RX metadata extraction matching expected packet properties. Hardware or emulator tests should cover both TLV64 and QCC2072 TLV32 REO command/status layouts.
