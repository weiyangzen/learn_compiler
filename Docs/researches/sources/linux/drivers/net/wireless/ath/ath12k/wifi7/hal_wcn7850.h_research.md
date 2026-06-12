# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/hal_wcn7850.h

## Purpose
This header exposes the WCN7850 HAL surface to the rest of the Wi-Fi 7 driver. It declares the WCN7850 HAL ops table, register table, TCL-to-WBM RBM map, HAL parameters, RX descriptor helper functions, and SRNG configuration constructor.

## Important APIs/data structures
The exported constants are `hal_wcn7850_ops`, `wcn7850_regs`, `ath12k_hal_tcl_to_wbm_rbm_map_wcn7850`, and `ath12k_hw_hal_params_wcn7850`. The declared functions cover RX descriptor parsing and mutation: L3 padding, end-TLV copy, MPDU tag/PPDU ID, MSDU length set, payload pointer, MPDU/MSDU offsets, descriptor size, source link ID, crypto header extraction, 802.11 header extraction, descriptor data aggregation, and SRNG config creation.

## Control flow
There is no executable flow in the header. It permits common initialization code to select WCN7850 ops and permits RX/datapath code to call chip-specific descriptor helpers through either direct declarations or function pointers.

## Dependencies
It includes `../hal.h`, `hal_rx.h`, and wifi7 `hal.h`. It relies on definitions for `struct hal_ops`, `struct ath12k_hw_regs`, `struct ath12k_hal_tcl_to_wbm_rbm_map`, `struct ath12k_hw_hal_params`, `struct hal_rx_desc`, `struct hal_rx_desc_data`, `struct ath12k_hal`, `struct ieee80211_hdr`, and `enum hal_encrypt_type`.

## Integration points
`hal_wcn7850.c` implements the declarations. `hw.c` chooses WCN7850-class hardware params, while common HAL code consumes `hal_wcn7850_ops` and `wcn7850_regs` during init. RX paths use these functions to bridge from raw WCN7850 descriptor memory into common ath12k RX metadata.

## Risks
The header exports a broad chip-specific API, so mismatches between declaration and implementation will fail build. Direct callers must avoid using WCN7850 helpers for QCN9274/QCC2072 descriptors. The repeated inclusion of common and wifi7 `hal.h` variants reflects the split architecture and can hide subtle dependency ordering issues.

## Test/build signals
Header compile coverage validates prototypes against implementation and dependent type visibility. Runtime signals are inherited from WCN7850 HAL initialization and RX descriptor parsing tests.
