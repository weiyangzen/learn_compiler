# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/hal_rx_desc.h

## Purpose
This header describes Wi-Fi 7 RX descriptor wire layouts for QCN9274-style, compact, WCN7850, and QCC2072 receive paths. It is the low-level schema used by chip-specific accessor code to interpret MPDU start TLVs, MSDU end TLVs, packet header TLVs, payload offsets, decrypt status, checksum status, peer IDs, sequence data, PN/key material, PHY metadata, and compact descriptor selection masks.

## Important APIs/data structures
`enum rx_desc_decrypt_status_code` defines the hardware decrypt result values used by RX descriptor accessors. `struct rx_mpdu_start_qcn9274` and `struct rx_mpdu_start_qcn9274_compact` model the full and compact MPDU-start metadata, including REO destination, PN, peer metadata, SW peer ID, addresses, sequence control, QoS/HT control, ML addresses, and validity bits.

`struct rx_msdu_end_qcn9274` and `struct rx_msdu_end_qcn9274_compact` define end-of-MSDU metadata such as L3/L4 offsets, decap format, RSSI/rate/bandwidth/NSS, checksum failures, decrypt status, MSDU length, aggregation state, and error flags. `struct hal_rx_desc_wcn7850`, `struct hal_rx_desc_qcc2072`, `struct hal_rx_desc_qcn9274_compact`, and wrapper `struct hal_rx_desc` provide the chip-specific descriptor containers consumed by the HAL.

## Control flow
There is no executable code. The control flow is implicit in descriptor interpretation: hardware emits MPDU start, optional payload/header TLVs, and MSDU end fields; software chooses the appropriate descriptor layout and reads the fields with the defined masks. Compact select/WMASK macros identify which portions of a compact descriptor are present or meaningful.

## Dependencies
This file depends on standard Linux bit macros and endian integer types made available by the surrounding HAL include graph. It is used by `hal_wcn7850.c` in this subset and by common HAL/RX code outside the listed files through the `struct hal_rx_desc` abstraction.

## Integration points
WCN7850 accessors read fields such as `RX_MSDU_END_INFO5_FIRST_MSDU`, `RX_MSDU_END_INFO10_MSDU_LENGTH`, `RX_MSDU_END_INFO12_RATE_MCS`, `RX_MSDU_END_INFO13_*_ERR`, `RX_MSDU_END_INFO14_DECRYPT_STATUS_CODE`, and MPDU-start PN/key/address bits. Higher datapath code receives parsed results through `struct hal_rx_desc_data` and WBM/REO release paths.

## Risks
The file contains a likely typo, `GNEMASK_ULL(57, 54)`, in the EHT OFDMA EB2 MCS mask; if compiled in a path that uses that macro, it should fail build. Descriptor structs must match hardware byte-for-byte; changing packing, field widths, or masks can break RX parsing. The header also includes similarly named fields with typos in identifiers, such as `FITLER` and `INRA_BSS`, which may be harmless ABI names but increase maintenance risk.

## Test/build signals
Compiler coverage should catch undefined macros and layout syntax errors. Practical validation requires RX descriptor parsing on WCN7850/QCN9274/QCC2072 hardware, encrypted traffic to exercise PN/decrypt fields, checksum-offload traffic, and monitor captures to verify PHY/rate metadata.
