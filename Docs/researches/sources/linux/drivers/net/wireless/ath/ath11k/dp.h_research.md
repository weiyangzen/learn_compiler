# Research: sources/linux/drivers/net/wireless/ath/ath11k/dp.h

## Purpose

`dp.h` is the shared ath11k datapath and HTT protocol header. It defines the in-memory datapath objects used by `dp.c`, RX, TX, monitor, peer, and debug code, plus the host-target HTT message formats for SRNG setup, RX ring selection, PPDU stats, full monitor mode, peer map/unmap events, packet logging, extended stats, and backpressure events. It also declares the datapath setup, teardown, peer, ring, descriptor, and shadow timer APIs implemented in `dp.c` or adjacent datapath files.

## Important APIs And Data Structures

- Datapath state objects:
  - `struct dp_rx_tid` tracks per-peer RX reorder/TID state, fragment tracking, timers, descriptor memory, and BA window state.
  - `struct dp_srng` stores aligned and unaligned DMA addresses, size, HAL ring ID, and cacheability for an SRNG.
  - `struct dp_rxdma_ring` combines an SRNG with an IDR and lock for RX buffers.
  - `struct dp_tx_ring` stores TCL data/completion rings, TX buffer IDR, TX status ring memory, and completion head/tail indices.
  - `struct ath11k_pdev_dp` stores per-radio datapath state including RX refill rings, RXDMA rings, monitor rings, monitor data, TX pending counts, and wait queue.
  - `struct ath11k_dp` stores SOC-level datapath state: HTT endpoint/version, link descriptor banks, common rings, TX rings, REO command lists, scatter list, locks, and shadow timers.
- Monitor and descriptor helpers include `enum dp_mon_status_buf_state`, `struct ath11k_pdev_mon_stats`, `struct ath11k_mon_data`, `struct dp_full_mon_mpdu`, and `struct dp_link_desc_bank`.
- Ring and resource constants define sizes and limits for TX/RX completion rings, REO rings, RXDMA refill/monitor rings, descriptor banks, cookies, buffer sizes, and shadow timer intervals.
- HTT H2T protocol definitions include `enum htt_h2t_msg_type`, `struct htt_ver_req_cmd`, `struct htt_srng_setup_cmd`, `struct htt_ppdu_stats_cfg_cmd`, `struct htt_rx_ring_selection_cfg_cmd`, `struct htt_rx_ring_tlv_filter`, and `struct htt_rx_full_monitor_mode_cfg_cmd`.
- HTT T2H protocol definitions include `enum htt_t2h_msg_type`, version/peer map/unmap messages, backpressure ring IDs, `struct ath11k_htt_ppdu_stats_msg`, generic `struct htt_tlv`, PPDU stats payload structs, `struct htt_pktlog_msg`, and extended stats request/response structs.
- Inline `ath11k_dp_get_mac_addr()` converts split firmware MAC address words to a byte address with endian handling.
- Public prototypes expose `ath11k_dp_service_srng()`, `ath11k_dp_htt_connect()`, `ath11k_dp_vdev_tx_attach()`, allocation/free functions, peer setup/cleanup, SRNG setup/cleanup, link descriptor setup/cleanup, and shadow timer functions.

## Control Flow

This header mostly defines data and ABI layout, but it encodes several expected flows:

1. Host sends HTT H2T setup/config messages using the packed command structs and bit masks defined here.
2. Firmware sends HTT T2H messages identified by `HTT_T2H_MSG_TYPE`, and receive handlers decode the union-compatible payloads and TLVs using the masks and structs here.
3. PPDU stats parsing starts from `ath11k_htt_ppdu_stats_msg`, then iterates `struct htt_tlv` records and fills `struct htt_ppdu_stats`/`struct htt_ppdu_user_stats`.
4. Datapath initialization creates `struct ath11k_dp` rings and descriptor banks using constants from this header, while per-PDEV and per-peer setup fills `ath11k_pdev_dp` and `dp_rx_tid`.
5. Interrupt servicing and RX/TX code use the ring, IDR, and cookie layouts to map hardware completions back to SKBs, RX buffers, peers, and radios.

## Dependencies

- Includes `hal_rx.h` and forward-declares ath11k, HAL, and IRQ-group structures used by prototypes and object fields.
- Uses Linux kernel types/macros such as `u8`, `u16`, `u32`, `u64`, `s8`, `s32`, `dma_addr_t`, `struct timer_list`, `struct sk_buff`, `struct list_head`, `struct idr`, `spinlock_t`, `atomic_t`, `wait_queue_head_t`, `GENMASK`, `BIT`, and `__packed`.
- Depends on HAL ring and RX monitor types such as `struct hal_reo_dest_ring`, `struct hal_wbm_release_ring`, `struct hal_wbm_idle_scatter_list`, `struct hal_rx_mon_ppdu_info`, and `struct hal_sw_mon_ring_entries`.
- Shares HTT definitions with debugfs HTT stats, TX, RX, monitor, and peer event handling code.

## Integration Points

- `dp.c` implements most lifecycle functions declared here and consumes the ring/resource constants.
- TX code uses `dp_tx_ring`, TX descriptor ID masks, TCL metadata masks, HTT TX completion layout, PPDU stats rate/completion fields, and H2T command types.
- RX code uses `dp_rx_tid`, RXDMA ring definitions, RX buffer cookie masks, monitor state, RX ring selection filters, full monitor mode configuration, and T2H peer/security/event definitions.
- Debugfs HTT stats code uses the extended stats request/response structs and peer/PDEV statistic relationships defined alongside `debugfs_htt_stats.h`.
- Hardware parameter code supplies ring masks and limits that must match these constants and enum values.

## Risks

- The HTT structs are firmware ABI. Any field order, packing, mask, or enum-value mismatch can break host-target communication or produce incorrect parsing.
- `HTT_TX_WBM_COMP_INFO0_REINJECT_REASON` is defined twice with the same value, which is harmless for the preprocessor but signals copy/paste fragility.
- Several names contain historical typos such as `FLASG`; renaming them would ripple through call sites, but using them incorrectly is easy.
- Ring size constants directly affect memory use and interrupt behavior. Changes can cause allocation failures, latency regressions, or firmware incompatibility.
- Endianness handling is explicit only in helpers like `ath11k_dp_get_mac_addr()`; other wire fields assume callers use the correct conversion or native little-endian interpretation.
- Many arrays encode firmware-defined dimensions. Off-by-one assumptions in parser code can lead to out-of-bounds access or dropped stats.

## Test And Build Signals

- Build signal: compile all ath11k datapath, TX, RX, monitor, peer, and debugfs objects that include this header to catch prototype and type regressions.
- ABI signal: firmware bring-up should complete HTT version negotiation, SRNG setup, RX ring selection, and peer map/unmap handling without unknown message/tag warnings.
- Datapath signal: TX completion, RX refill, monitor mode, PPDU stats, packet logging, and extended stats should all operate because each exercises different pieces of this header.
- Static checks should focus on packed flexible layouts, duplicate macro definitions, array bounds, and mask use with `FIELD_GET()`/`FIELD_PREP()`.
