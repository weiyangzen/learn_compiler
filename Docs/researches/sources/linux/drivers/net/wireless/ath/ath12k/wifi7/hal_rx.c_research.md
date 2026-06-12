# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/hal_rx.c

## Purpose

`hal_rx.c` implements common Wi-Fi 7 RX/REO HAL behavior. It builds REO commands, parses REO/WBM error releases, encodes and decodes buffer address information, converts RX MSDU link descriptors into software lists, parses REO status records, initializes REO queue descriptors and command rings, and programs global REO hardware behavior.

## Important APIs/Data Structures

- REO command builders: `ath12k_wifi7_hal_reo_cmd_queue_stats()`, `ath12k_wifi7_hal_reo_cmd_flush_cache()`, `ath12k_wifi7_hal_reo_cmd_update_rx_queue()`, and public dispatcher `ath12k_wifi7_hal_reo_cmd_send()`.
- Buffer helpers: `ath12k_wifi7_hal_rx_buf_addr_info_set()`, `ath12k_wifi7_hal_rx_buf_addr_info_get()`, `ath12k_wifi7_hal_rx_msdu_link_info_get()`, `ath12k_wifi7_hal_rx_reo_ent_paddr_get()`, and `ath12k_wifi7_hal_rx_reo_ent_buf_paddr_get()`.
- Error parsing: `ath12k_wifi7_hal_desc_reo_parse_err()` and `ath12k_wifi7_hal_wbm_desc_parse_err()` extract release source, push reason, error code, cookies, RBM, hardware cookie-conversion status, and MSDU boundary flags.
- RX list/release helpers: `ath12k_wifi7_hal_rx_msdu_list_get()` and `ath12k_wifi7_hal_rx_msdu_link_desc_set()`.
- REO status parsers normalize queue stats, flush queue, flush cache, unblock cache, timeout-list, threshold, and update-queue status records into `struct hal_reo_status`.
- REO queue/ring setup APIs: `ath12k_wifi7_hal_reo_qdesc_size()`, `ath12k_wifi7_hal_reo_qdesc_setup()`, `ath12k_wifi7_hal_reo_init_cmd_ring_tlv64()`, `ath12k_wifi7_hal_reo_init_cmd_ring_tlv32()`, `ath12k_wifi7_hal_reo_hw_setup()`, and `ath12k_wifi7_hal_reo_shared_qaddr_cache_clear()`.

## Control Flow

`ath12k_wifi7_hal_reo_cmd_send()` locks the source SRNG, begins ring access, gets the next command entry, dispatches to the command builder for queue stats, flush cache, or update RX queue, then ends access and unlocks. The builders use `hal->ops->reo_cmd_enc_tlv_hdr`, so QCN9274 and QCC2072 can select TLV64 or TLV32 command wrapping while sharing command body encoding.

RX error handling flows from hardware release descriptors into `ath12k_wifi7_hal_desc_reo_parse_err()` for REO destination errors or `ath12k_wifi7_hal_wbm_desc_parse_err()` for WBM releases. WBM parsing branches on hardware cookie-conversion completion because converted descriptors carry cookie/RBM/virtual-address fields in a different layout. REO queue descriptor setup computes BA-window-dependent descriptor size, initializes headers with debug magic, applies PN-check policy, and preinitializes extension descriptors for QoS TIDs. REO hardware setup enables aging and aging flush, routes fragments/BARs to the exception ring, programs timeout thresholds, and writes hash maps.

## Dependencies

This file includes debug, generic HAL, HIF, Wi-Fi 7 TX/RX/HAL/descriptor headers. It depends on SRNG access functions, endian-aware bit helpers, `ath12k_hif_read32()`/`ath12k_hif_write32()`, `ath12k_tid_to_ac()`, `struct ath12k_hal_reo_cmd`, `struct ath12k_dp`, and hardware descriptor structures from `hal_desc.h`.

## Integration Points

Chip operation tables in `hal_qcn9274.c` and `hal_qcc2072.c` reference these functions for REO command-ring initialization, REO hardware setup, RX buffer address conversion, idle RX list construction, REO entrance buffer parsing, shared queue-address cache clearing, and status handling. The DP RX path consumes the parsed `hal_rx_wbm_rel_info`, `hal_rx_msdu_list`, and `hal_reo_status` outputs.

## Risks

- Unsupported REO command types return `-EOPNOTSUPP`; callers must not assume flush queue, unblock cache, or timeout-list commands are implemented through `ath12k_wifi7_hal_reo_cmd_send()`.
- `ath12k_wifi7_hal_reo_cmd_flush_cache()` mutates `hal->current_blk_index` and uses `hal->avail_blk_resource`; incorrect status handling can leak or reuse blocking resources.
- `ath12k_wifi7_hal_wbm_desc_parse_err()` expects RBM `HAL_RX_BUF_RBM_SW3_BM`; other RBM values increment invalid stats and fail parsing.
- `ath12k_wifi7_hal_rx_msdu_list_get()` writes first/last flags into descriptor info fields while walking link descriptors, so callers must provide mutable descriptor memory.
- `ath12k_wifi7_hal_reo_shared_qaddr_cache_clear()` requires `dp->dp_lock` to be held and asserts that locking contract.

## Test/Build Signals

Build coverage should include both TLV64 and TLV32 command-ring initialization paths through QCN9274 and QCC2072 operation tables. Runtime signals include successful REO command submission without `-ENOBUFS`, correct command numbers in REO status responses, sane WBM/REO error counters, valid RX buffer cookies/RBMs and physical addresses, correct BA-window queue descriptor sizing, and REO hardware setup producing expected fragment/BAR routing and aging behavior.
