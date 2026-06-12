# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/fw.h

## Purpose
This header defines RTL8723BE firmware command IDs, firmware power-state bits, command buffer packing macros, reserved-page page arithmetic, and public firmware command APIs.

## Important APIs/data structures
- Firmware image/address constants include size, start/end address, page size, and polling delay values inherited from the 8192C/8723 family naming.
- RPWM/FW PS bits include RF-on, register-active, ACK, toggle, clock-on/off, state masks, and derived states for active, RF-on, RF-off, and low-power RF-off.
- `enum rtl8723b_h2c_cmd` enumerates H2C IDs for reserved pages, media-status report, keep-alive, power mode, P2P PS offload, RA mask, and RSSI report.
- `pagenum_128` rounds byte lengths to 128-byte firmware pages.
- `SET_H2CCMD_*` macros pack power-mode, media-status, and reserved-page-location command payloads.
- Public declarations expose H2C fill, power mode, media status, reserved pages, and P2P PS offload.

## Control flow
The header has no runtime control flow. Its macros write command bytes and bitfields into caller-provided buffers that are later submitted by `fw.c`.

## Dependencies
It depends on kernel `BIT`, `GENMASK`, and `u8p_replace_bits` helpers. It assumes rtlwifi/mac80211 types are visible before the prototypes are used.

## Integration points
`fw.c` uses the command IDs and payload macros directly. `hw.c` uses firmware power-state macros for RPWM/CPWM transitions and calls the declared command routines from `set_hw_reg`. `dm.c` and rate-control code use H2C IDs from this header through `rtl8723be_fill_h2c_cmd`.

## Risks
The command buffer macros use pointer arithmetic on untyped buffers; incorrect command length or offset assumptions can corrupt H2C payloads. `FW_PWR_STATE_ACTIVE` and `FW_PWR_STATE_RF_OFF` are defined twice, which is harmless because the values match but creates maintenance noise. The typo-like `H2C_PWEMODE_LENGTH` name is part of the local API and must be used consistently.

## Test/build signals
Compilation validates macro names and function prototypes. Runtime validation includes correct firmware LPS transitions, media-status reporting, reserved-page setup, rate-mask updates, and absence of H2C mailbox command failures.
