# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/hal_wcn7850.c

## Purpose
This file provides the WCN7850-specific Wi-Fi 7 HAL implementation: SRNG ring templates, register offsets, RX descriptor accessors, RX metadata extraction, SRNG configuration construction, TCL-to-WBM return-buffer mapping, HAL parameter defaults, and the `hal_wcn7850_ops` operation table.

## Important APIs/data structures
`hw_srng_config_template` defines base SRNG metadata for REO, TCL, CE, WBM, RXDMA, and monitor-related rings. `wcn7850_regs` supplies WCN7850 register offsets used by common HAL macros. RX helpers read or mutate fields inside `struct hal_rx_desc_wcn7850`, including first/last MSDU, L3 padding, encryption type, decap type, sequence number, MSDU length, rate, bandwidth, NSS, TID, peer ID, address fields, checksum state, decrypt state, and error bitmap.

`ath12k_hal_extract_rx_desc_data_wcn7850()` is the main aggregation point that converts first and last RX descriptors into `struct hal_rx_desc_data`. `ath12k_hal_srng_create_config_wcn7850()` duplicates the template and fills WCN7850-specific register starts, sizes, max ring counts, and disabled rings. `hal_wcn7850_ops` exports the WCN7850 implementation to common ath12k HAL code.

## Control flow
Initialization calls `ath12k_hal_srng_create_config_wcn7850()`, which allocates a per-HAL SRNG config copy and patches entries one ring class at a time. RX processing enters through function pointers in `hal_wcn7850_ops`: descriptor data is pulled with small inline accessors, crypto and 802.11 headers are reconstructed when needed, errors are mapped to `HAL_RX_MPDU_ERR_*`, and payload/MSDU offsets are returned to higher RX code. TX and REO paths delegate to shared wifi7 helper functions through the same ops table.

## Dependencies
The file includes `hal_desc.h`, `hal_wcn7850.h`, `hw.h`, `hal.h`, and `hal_tx.h`. It depends heavily on descriptor layouts and masks from `hal_rx_desc.h`, register macros from wifi7/common HAL headers, Linux memory allocation (`kmemdup`, `GFP_KERNEL`), endian helpers, `ether_addr_copy()`, and hardware ops/data structures defined outside the listed files.

## Integration points
`hw.c` selects WCN7850 hardware params that lead to WCN7850 HAL initialization. Common HAL code calls `hal_wcn7850_ops.create_srng_config`, RX descriptor callbacks, CE descriptor callbacks, REO setup callbacks, and TX callbacks. `ath12k_hal_tcl_to_wbm_rbm_map_wcn7850` ties TCL rings to WBM release rings and RBM IDs used by TX/RX buffer return paths.

## Risks
Most functions assume the descriptor is exactly WCN7850-shaped and that caller-provided first/last descriptors correspond to the right MSDU. Misconfigured SRNG `reg_start`/`reg_size` values can break ring operation globally. `ath12k_hal_rx_desc_get_msdu_src_link_wcn7850()` currently returns `0`, so multi-link source-link reporting is not implemented here. The duplicate `HAL_PPE2TCL` max-ring clearing is harmless but suggests copy/paste risk in ring disablement.

## Test/build signals
Build verifies that register macros, descriptor fields, and HAL ops members are available. Runtime validation should cover WCN7850 probe/init, SRNG creation, RX data and monitor paths, encrypted RX header reconstruction, checksum offload results, TX completion, and REO queue operation.
