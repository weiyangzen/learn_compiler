# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/fw.h

## Purpose
This header defines RTL8723AE firmware image limits, firmware-header detection, H2C payload packing macros, and public firmware-command APIs.

## Important APIs/Data Structures
- Firmware constants define image size, download start/end addresses, page size, and polling delay.
- `IS_FW_HEADER_EXIST` recognizes supported firmware signatures `0x2300`, `0x2301`, and `0x2302`.
- `pagenum_128` computes 128-byte page counts.
- H2C macros fill power mode, join BSS report, and reserved-page location payloads.
- Public APIs send generic H2C commands, power mode commands, reserved page packets, join reports, and P2P PS offload commands.

## Control Flow
The header does not execute code. Its macros are expanded by `fw.c` and firmware download code to build command payloads and validate firmware headers.

## Dependencies
It relies on fixed-width integer types and firmware command ids from including translation units. Function declarations require `struct ieee80211_hw`.

## Integration Points
`fw.c` implements the declared functions. Dynamic management and Bluetooth coexistence code route firmware policy changes through `rtl8723e_fill_h2c_cmd`. Power-save code uses the power and reserved-page helpers.

## Risks
Payload macros write raw byte offsets and do not bounds-check caller buffers. Header signature checks are narrow and must match actual RTL8723AE firmware packaging. Size/address constants must stay synchronized with firmware download logic outside this file.

## Test/Build Signals
Compile success confirms macro/prototype use. Runtime signals include accepted firmware download, H2C commands completing, and working LPS/P2P reserved-page behavior.
