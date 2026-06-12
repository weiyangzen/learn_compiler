# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/hal_qcn9274.h

## Purpose

`hal_qcn9274.h` declares the QCN9274-family Wi-Fi 7 HAL symbols exported from `hal_qcn9274.c`. It exposes operation and register tables, HAL parameter tables, TCL-to-WBM RBM mappings, and QCN9274 compact RX descriptor helper functions.

## Important APIs/Data Structures

- Extern data declarations include `hal_qcn9274_ops`, `qcn9274_v1_regs`, `qcn9274_v2_regs`, `ipq5332_regs`, `ipq5424_regs`, `ath12k_hal_tcl_to_wbm_rbm_map_qcn9274`, `ath12k_hw_hal_params_qcn9274`, and `ath12k_hw_hal_params_ipq5332`.
- RX descriptor declarations include helpers for L3 padding, end-TLV copying, PPDU ID, MSDU length update, payload pointer, MPDU-start/MSDU-end offsets, descriptor size, source link ID, QCN9274 MPDU/MSDU word masks, crypto-header reconstruction, 802.11 header extraction, and normalized RX descriptor data extraction.

## Control Flow

This header is declarative. It allows common HAL initialization to bind QCN9274-family register/ops/parameter data and allows RX code to call family-specific descriptor helpers while preserving compile-time type checking.

## Dependencies

It includes Linux 802.11 and Ethernet helpers plus generic and Wi-Fi 7 ath12k HAL/RX headers. The declarations depend on `struct hal_rx_desc`, `struct hal_rx_desc_data`, `struct ieee80211_hdr`, `enum hal_encrypt_type`, and `DP_TCL_NUM_RING_MAX`.

## Integration Points

`hal.c` includes this header to populate hardware-version map entries for QCN9274 v1/v2, IPQ5332, and IPQ5424. Other HAL and RX code can include it when they need explicit QCN9274 descriptor offsets, masks, or descriptor extraction helpers. The exported operation table is the main bridge from generic ath12k data path logic into this chip-family implementation.

## Risks

- The header exposes helpers tied to the QCN9274 compact descriptor layout; they must not be used with QCC2072 or WCN7850 descriptor unions.
- Adding a new QCN9274-family chip requires keeping the extern declarations, `hal.c` hardware-version map, and register/parameter definitions synchronized.
- The declared word-mask helpers encode descriptor parser expectations; stale masks would cause RX descriptor parsing drift.

## Test/Build Signals

Compilation should validate that every extern declaration has a matching definition in `hal_qcn9274.c` and that include dependencies provide all required types. Runtime signals are indirect: correct chip selection, successful SRNG setup with QCN9274-family register tables, and RX descriptor parsing that matches QCN9274 compact layout.
