# Research: sources/linux/drivers/net/wireless/ath/ath11k/hal_desc.h

## Purpose
`hal_desc.h` defines the hardware descriptor formats and bitfields used by ath11k HAL, data path, CE transport, REO, TCL, WBM, and monitor RX parsing. It is the low-level descriptor contract between host software and firmware/hardware rings.

## Important APIs/Data Structures
`struct ath11k_buffer_addr` is the common physical-address descriptor with low address bits, high address bits, return buffer manager, and software cookie. `enum hal_tlv_tag` defines hardware TLV tags for PHY/MAC TX/RX events, TCL commands, REO commands/statuses, WBM rings, RX monitor status, and related descriptor types.

RX descriptor structures include `struct rx_mpdu_desc`, `struct rx_msdu_desc`, `struct hal_reo_dest_ring`, `struct hal_reo_entrance_ring`, `struct hal_sw_monitor_ring`, `struct hal_rx_msdu_link`, `struct hal_rx_reo_queue`, and `struct hal_rx_reo_queue_ext`. They describe MPDU/MSDU metadata, REO destination reasons/errors, REO entrance buffers, monitor status buffers, linked MSDU descriptors, and reorder queue state.

TX and control descriptor structures include `struct hal_tcl_data_cmd`, `struct hal_tcl_gse_cmd`, `struct hal_tcl_status_ring`, `struct hal_ce_srng_src_desc`, `struct hal_ce_srng_dest_desc`, `struct hal_ce_srng_dst_status_desc`, and `struct hal_tx_rate_stats`.

WBM structures and enums include `struct hal_wbm_link_desc`, `struct hal_wbm_release_ring`, `struct hal_wbm_buffer_ring`, `enum hal_wbm_rel_src_module`, `enum hal_wbm_rel_desc_type`, `enum hal_wbm_rel_bm_act`, `enum hal_wbm_tqm_rel_reason`, and HTT TX completion fields. `struct hal_desc_header` and the descriptor owner/buffer type enums are used for REO queue descriptor headers.

## Control Flow
This file is declarative, but its descriptor layouts drive many runtime flows. TX code fills `hal_tcl_data_cmd` entries and posts them to TCL rings. RX code reads REO destination, WBM release, REO entrance, and monitor ring descriptors to recover DMA addresses, cookies, error reasons, MSDU counts, and PPDU ids. REO command code writes command descriptors and parses status descriptors using the matching status layouts.

The common `ath11k_buffer_addr` fields allow descriptors to move through hardware blocks while preserving a host cookie and return-buffer-manager routing decision. WBM release descriptors are the convergence point for TX completion, RX error release, and software release actions.

## Dependencies
The header includes `core.h` before its include guard, so it depends on core ath11k and kernel definitions. It uses kernel bitfield macros, packed structures, fixed-width integer types, and descriptor constants referenced by `hal.h`, `hal_rx.c`, `hal_tx.c`, and other ath11k data-path code.

## Integration Points
`hal_tx.c` writes TCL fields defined here. `hal_rx.c` reads REO, WBM, monitor, and REO status structures from this header. `hal.h` re-exports many of these definitions through public HAL APIs. CE transport code relies on the CE source/destination/status descriptor sizes and fields. Firmware and hardware consume or produce the exact packed layouts defined in this file.

## Risks
This file has a very large hardware surface area; small bitfield or structure packing mistakes can break DMA ring communication. Since structures are packed and often cast directly from ring memory, alignment and endian handling must be preserved by callers. Some names are reused across related descriptor families, so callers must select the correct descriptor variant for the hardware block and SoC. The header contains a broad TLV enum and many status fields, making incomplete updates likely when new hardware TLVs are introduced.

## Test/Build Signals
Build signals are broad: any mismatch in descriptor type names or masks usually breaks ath11k compilation. Runtime signals include valid TCL submissions, WBM completions, CE transfers, REO command statuses, and monitor TLV parsing. Useful validation includes TX/RX traffic, RX error-path injection where possible, monitor-mode capture, and firmware boot/service startup that exercises CE descriptors.
