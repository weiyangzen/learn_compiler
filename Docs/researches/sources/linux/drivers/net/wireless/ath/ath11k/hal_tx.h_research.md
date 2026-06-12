# Research: sources/linux/drivers/net/wireless/ath/ath11k/hal_tx.h

## Purpose
`hal_tx.h` declares the TX HAL input/output structures and public TX helper APIs. It defines how upper data-path code describes a TCL transmit command and how WBM transmit completion status is represented after descriptor parsing.

## Important APIs/Data Structures
`struct hal_tx_info` is the main TX command input structure. It contains metadata flags, ring id, descriptor id, TCL descriptor type, encapsulation type, DMA address, data length, packet offset, encryption type, two flag words, AST address-search flags and indexes, TID, search type, LMAC id, DSCP/TID table index, mesh enable flag, and return buffer manager id.

`struct hal_tx_status` is the parsed TX completion representation with WBM release source, TQM release reason/status, ACK RSSI, flags for MSDU/rate properties, PPDU id, try count, TID, peer id, and raw rate statistics. The header also defines TX status flags such as first/last MSDU, MSDU-in-AMSDU, rate validity, LDPC, STBC, and OFDMA.

Public APIs are `ath11k_hal_tx_cmd_desc_setup()`, `ath11k_hal_tx_set_dscp_tid_map()`, `ath11k_hal_reo_cmd_send()`, and `ath11k_hal_tx_init_data_ring()`.

## Control Flow
Callers fill `hal_tx_info`, then pass it with a descriptor buffer to `ath11k_hal_tx_cmd_desc_setup()`, which writes the hardware TCL command. During hardware/ring setup, callers can initialize TCL data ring TLV headers with `ath11k_hal_tx_init_data_ring()` and program DSCP-to-TID tables with `ath11k_hal_tx_set_dscp_tid_map()`. REO command send is declared here even though it is implemented in RX HAL code, making it visible to TX/data-path code that may need REO command submission.

## Dependencies
The header includes `hal_desc.h` and `core.h`. It depends on HAL descriptor enums such as `hal_tcl_desc_type`, `hal_tcl_encap_type`, `hal_encrypt_type`, `hal_wbm_rel_src_module`, and `hal_wbm_tqm_rel_reason`, plus `dma_addr_t`, `struct ath11k_base`, and `struct hal_srng`.

## Integration Points
`hal_tx.c` implements most declarations. Data path TX code is the main consumer of `hal_tx_info` and the TX descriptor setup helper. Completion parsing elsewhere uses `hal_tx_status` and the status flag definitions to pass WBM/TQM results upward. The DSCP/TID map API integrates with TCL hardware register programming through HIF.

## Risks
`hal_tx_info` exposes low-level descriptor fields directly, so incorrect caller values can produce valid-looking but semantically wrong hardware descriptors. TX status flags mirror descriptor bits but are not parsed in this header, so parser and consumer assumptions must remain aligned. The REO command prototype in a TX header is a cross-domain coupling that can obscure ownership. Mesh-specific setup depends on SoC-specific hardware ops.

## Test/Build Signals
Compile signals verify descriptor enum availability and API signatures. Runtime validation should cover TX descriptor submission, WBM/TQM completion parsing, QoS mapping, encrypted and unencrypted traffic, and mesh TX paths when supported. A successful ath11k bring-up with sustained TX and no TCL/WBM completion errors is the main integration signal.
