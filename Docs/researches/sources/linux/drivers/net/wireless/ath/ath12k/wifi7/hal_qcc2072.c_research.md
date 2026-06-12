# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/hal_qcc2072.c

## Purpose

`hal_qcc2072.c` provides the QCC2072-specific Wi-Fi 7 HAL binding. It supplies the QCC2072 register table, RX descriptor accessors for `struct hal_rx_desc_qcc2072`, QCC2072-specific REO command/status sizing and TLV32 status decoding, and the `hal_qcc2072_ops` table used by common ath12k code.

## Important APIs/Data Structures

- `qcc2072_regs` is the chip register map for TCL, WBM, REO, CE, PCIe, PPE release, reset, and QRTR node registers.
- RX descriptor helpers read and write QCC2072 descriptor fields: MSDU length, 802.11 header fields, crypto header bytes, MPDU start tag, PPDU ID, payload pointer, first/last MSDU flags, encryption type, decap type, mesh control, sequence validity/number, rate metadata, peer/TID, multicast/broadcast, checksum status, decrypt status, and MPDU error bitmap.
- `ath12k_hal_extract_rx_desc_data_qcc2072()` fills `struct hal_rx_desc_data` from the first and last RX descriptors in an MPDU/MSDU sequence.
- `ath12k_hal_srng_create_config_qcc2072()` starts from the WCN7850 SRNG config, then overrides REO command/status entry sizes to use QCC2072 TLV32 queue-stats command/status structs.
- `ath12k_hal_reo_status_dec_tlv_hdr_qcc2072()` decodes a TLV32 header and returns the real status pointer after QCC2072 padding.
- `hal_qcc2072_ops` combines QCC2072 RX accessors with common Wi-Fi 7 SRNG, CE, REO, WBM, cookie-conversion, and RX-list helpers.

## Control Flow

QCC2072 initialization is selected by the hardware-version map in `hal.c`, which installs `qcc2072_regs` and `hal_qcc2072_ops`. When SRNG configuration is requested, QCC2072 delegates most layout to `ath12k_hal_srng_create_config_wcn7850()`, then corrects REO command and status entry sizes for its TLV32-padded queue-stats structures. RX processing enters through `hal_qcc2072_ops.extract_rx_desc_data`, which calls the local field readers and normalizes the result for common RX code. REO status decoding uses the QCC2072 TLV32 decoder so common REO status consumers see the descriptor body, not the padded wrapper.

## Dependencies

This file includes `hal_qcc2072.h` and `hal_wcn7850.h`. It depends on QCC2072 RX descriptor union members exposed through `struct hal_rx_desc`, descriptor masks from the RX descriptor headers, common Wi-Fi 7 helpers from `hal.c`, common RX helper implementations from `hal_rx.c`, and WCN7850 SRNG configuration support.

## Integration Points

The `hal_qcc2072_ops` table is the main integration surface. Common ath12k code reaches QCC2072 descriptor extraction, TLV encoding/decoding, SRNG setup, CE descriptor setup, REO hardware setup, WBM idle-list setup, cookie conversion, and RX buffer-address parsing through these callbacks. `ath12k_wifi7_hal_init()` binds this table for `ATH12K_HW_QCC2072_HW10`.

## Risks

- QCC2072 reuses WCN7850 SRNG configuration; any WCN7850-specific register or ring assumption that differs on QCC2072 must be explicitly overridden.
- `ath12k_hal_rx_desc_get_msdu_src_link_qcc2072()` always returns `0`, so multi-link source-link reporting is absent or intentionally unsupported for this descriptor path.
- `ath12k_hal_rx_desc_copy_end_tlv_qcc2072()` copies `sizeof(struct rx_msdu_end_qcn9274)` into a QCC2072 descriptor field, so this relies on compatible end-TLV layout.
- `qcc2072_regs` marks REO queue descriptor LUT base registers as undefined; generic REO LUT helpers must not be used blindly on this chip.
- Crypto header construction depends on PN byte extraction and key ID interpretation matching QCC2072 RX descriptor layout.

## Test/Build Signals

Build signals include successful linkage with WCN7850 HAL config and common Wi-Fi 7 HAL/RX helpers. Runtime signals should include QCC2072 boot selecting `hal_qcc2072_ops`, SRNG setup with corrected REO command/status entry sizes, RX packets reporting sensible length/rate/TID/peer/error metadata, crypto header reconstruction for TKIP/CCMP/GCMP frames, and REO status parsing with the expected TLV32 command numbers.
