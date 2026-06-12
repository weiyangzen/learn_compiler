# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/hal_rx.h

## Purpose
This header defines the Wi-Fi 7 RX HAL contract shared by the datapath and chip-specific HAL implementations. It names RX monitor TLVs, PPDU/MPDU/MSDU status fields, HE/EHT radiotap extraction masks, REO queue/error helpers, and the exported RX/REO helper APIs used to parse hardware descriptors and program receive reorder state.

## Important APIs/data structures
`struct hal_rx_wbm_rel_info` is the parsed WBM release/error result passed upward from WBM descriptors, carrying cookie, source, push reason, error code, first/last/continuation flags, descriptor pointer, checksum-complete state, and peer metadata.

`struct hal_rx_mon_status_tlv_hdr`, `enum hal_rx_mon_status`, and the PPDU/MPDU/MSDU structs model monitor/status TLVs for PPDU start/end, user stats, PHY signatures, RSSI, frame bitmap ACK, response request, and RX classification. The header also defines HE and EHT radiotap mask/shift constants and EHT RU encoding helpers for 80/160/320 MHz cases.

The public function prototypes cover REO status decode (`ath12k_wifi7_hal_reo_*_status()`), RX buffer address set/get, REO/WBM error parsing, RX MSDU list extraction, REO command ring initialization, REO hardware setup, queue descriptor setup, and shared queue-address cache clearing.

## Control flow
The header itself has no executable control flow. It shapes flow by giving implementation files stable parse targets: raw REO/WBM/RX descriptor words are decoded with the masks here, converted into compact status structs, then consumed by higher datapath code for buffer recycling, reorder handling, monitor metadata, and error reporting. REO setup flows in the opposite direction: caller-supplied queue or ring parameters are encoded through these declarations into hardware-facing descriptors.

## Dependencies
It includes `hal_desc.h` and assumes Linux bitfield helpers such as `BIT`, `GENMASK`, `GENMASK_ULL`, and endian-aware `le32_get_bits()` style helpers are available through included HAL/kernel headers. Many declarations refer to types defined outside this file, including `struct ath12k_base`, `struct ath12k_dp`, `struct ath12k`, `struct hal_srng`, REO status descriptors, WBM release descriptors, and buffer address descriptors.

## Integration points
The chip-specific HAL ops in the wifi7 subset use these APIs to plug RX handling into the common ath12k datapath. WCN7850 RX descriptor accessors depend on `HAL_RX_MPDU_INFO_PN_GET_BYTE*`, `HAL_RX_MPDU_ERR_*`, and RX MSDU/MPDU bit definitions. REO command/status helpers are selected through `hal_ops` and used when the datapath initializes REO rings, queue descriptors, and error/release paths.

## Risks
The header is dense with hardware bit layouts, so off-by-one masks, incorrect endian handling, or stale descriptor layout assumptions can silently corrupt RX metadata. HE/EHT radiotap and RU definitions are particularly risk-prone because they encode standard-visible monitor information. Several APIs take raw `void *` or descriptor pointers and depend on the caller selecting the correct chip layout before parsing.

## Test/build signals
Build coverage should catch missing type definitions and syntax errors in prototypes. Runtime validation needs RX traffic, monitor-mode captures, reorder/BA sessions, encrypted traffic, and WBM/REO error paths to verify that the masks decode descriptor fields as expected.
