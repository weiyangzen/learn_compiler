# Research: sources/linux/drivers/net/wireless/ath/ath11k/hal_rx.c

## Purpose
`hal_rx.c` implements RX-side HAL helpers for REO command construction/status parsing, RX/WBM buffer address extraction, REO queue descriptor setup, monitor-status TLV parsing, and monitor/REO ring buffer metadata extraction. It converts hardware descriptors and TLVs into driver-facing structures such as `hal_reo_status`, `hal_rx_wbm_rel_info`, `hal_rx_mon_ppdu_info`, and `hal_sw_mon_ring_entries`.

## Important APIs/Data Structures
Public APIs implemented here include `ath11k_hal_reo_cmd_send()`, `ath11k_hal_rx_buf_addr_info_set()`, `ath11k_hal_rx_buf_addr_info_get()`, `ath11k_hal_rx_msdu_link_info_get()`, `ath11k_hal_desc_reo_parse_err()`, `ath11k_hal_wbm_desc_parse_err()`, `ath11k_hal_rx_reo_ent_paddr_get()`, `ath11k_hal_rx_msdu_link_desc_set()`, the REO status parsers, `ath11k_hal_reo_qdesc_size()`, `ath11k_hal_reo_qdesc_setup()`, `ath11k_hal_reo_init_cmd_ring()`, `ath11k_hal_rx_parse_mon_status()`, `ath11k_hal_rx_reo_ent_buf_paddr_get()`, and `ath11k_hal_rx_sw_mon_ring_buf_paddr_get()`.

Key internal helpers build TLV descriptors for `HAL_REO_CMD_GET_QUEUE_STATS`, `HAL_REO_CMD_FLUSH_CACHE`, and `HAL_REO_CMD_UPDATE_RX_QUEUE`; initialize REO descriptor headers with debug magic; and populate monitor per-user byte/OFDMA metadata. The file uses descriptor structures from `hal_desc.h`, RX monitor structures from `hal_rx.h`, SRNG helpers from `hal.h`, and HIF/debug helpers for hardware and logging integration.

## Control Flow
REO command submission locks the source ring, begins SRNG access, obtains the next source entry, fills it according to command type, starts the DP shadow timer, ends access, and unlocks. Unsupported REO command types warn and return errors. Flush-cache command creation may allocate a REO blocking-resource slot from `ab->hal.avail_blk_resource`.

Buffer helper flow is direct: pack/unpack `ath11k_buffer_addr`, walk RX MSDU link descriptors until an empty buffer address is found, validate REO/WBM error descriptors, and return physical address, cookie, RBM, and descriptor-bank metadata to higher data-path code.

REO status parsers cast the TLV value to the expected status descriptor, extract common command number/status fields, and populate the relevant union member in `struct hal_reo_status`. Queue stats additionally emits detailed debug logs.

REO queue descriptor setup computes extension descriptor needs from BA window and TID, writes the base descriptor header, queue number, AC, PN settings, BA window, retry behavior for single-window cases, and up to three extension descriptor headers for QoS TIDs.

Monitor parsing iterates TLVs in an RX status buffer. For each TLV it extracts tag, length, and user id, special-cases `HAL_RX_PPDU_END`, dispatches to `ath11k_hal_rx_parse_mon_status_tlv()`, advances with TLV alignment, and stops when PPDU done, buffer done, or the RX buffer limit is reached. TLV cases populate PPDU id, timing, rates, bandwidth, NSS, preamble type, RSSI, peer id, FCS counts, radiotap HE/VHT/HT fields, OFDMA/MU metadata, and RX duration.

## Dependencies
The implementation includes `debug.h`, `hal.h`, `hal_tx.h`, `hal_rx.h`, `hal_desc.h`, and `hif.h`. It relies on kernel primitives such as `FIELD_GET`, `FIELD_PREP`, `spin_lock_bh`, `ffs`, endian conversion helpers, `PTR_ALIGN`, DMA address helpers, and `sk_buff`. It calls external ath11k helpers including SRNG accessors, DP shadow timer start, `ath11k_tid_to_ac()`, hardware ops such as `mpdu_info_get_peerid`, WMI service-bit checks, and HE RU conversion.

## Integration Points
The file sits between descriptor-ring memory and ath11k data path logic. REO command helpers are used by RX reorder management. WBM/REO error parsers feed RX error handling and soc statistics. RX monitor TLV parsing feeds monitor-mode/radiotap status generation. REO queue descriptor setup is used when configuring per-peer/TID reorder queues. SRNG access and shadow timer calls integrate with the ring infrastructure defined in `hal.h`.

## Risks
Many functions cast raw ring memory to packed hardware descriptors; wrong descriptor type, endian handling, or TLV length assumptions can corrupt parsed state. `ath11k_hal_reo_cmd_flush_cache()` uses a small blocking-resource bitmap and updates `current_blk_index`, so concurrent or out-of-order status handling could mis-track resources if higher layers misuse it. Monitor parsing stops at `DP_RX_BUFFER_SIZE`, not the actual skb length, so correctness depends on buffer sizing contracts. HE/VHT radiotap field construction is bit-heavy and prone to subtle interpretation errors. `ath11k_hal_rx_msdu_link_info_get()` derives RBM from the first MSDU and stops on zero address, so malformed link descriptors can truncate or misreport cookies.

## Test/Build Signals
Build coverage requires all descriptor masks and structures to match `hal_desc.h` and `hal_rx.h`. Runtime signals include successful REO queue setup, no REO command ring `-ENOBUFS` under normal load, expected REO status numbers, valid RX/WBM error accounting, stable monitor-mode captures, and correct radiotap rate/RSSI/HE metadata. Useful tests include RX traffic with AMPDU reorder, monitor capture across 11n/11ac/11ax frames, induced RX error releases, and suspend/resume or shadow-register tests that exercise REO command timers.
