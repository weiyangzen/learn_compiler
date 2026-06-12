# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/fw.h

## Purpose
This header defines RTL8192EE firmware constants, H2C command IDs, power-state encodings, H2C payload setter macros, and firmware-control function prototypes. It is the public firmware interface for the RTL8192EE driver.

## Important APIs/Data Structures
- Firmware layout constants: size, start/end addresses, page size, polling delay, and polling timeout.
- `IS_FW_HEADER_EXIST()` recognizes RTL8192E firmware headers by signature.
- H2C payload lengths for reserved pages, power mode, join/media reports, AP offload, WoWLAN, keepalive, AOAC, and wake controls.
- Firmware power-state flags and helpers such as `FW_PS_RF_ON`, `FW_PS_REGISTER_ACTIVE`, `FW_PS_ACK`, `FW_PS_STATE()`, and `IS_IN_LOW_POWER_STATE_92E()`.
- `enum rtl8192e_h2c_cmd` enumerates firmware command IDs.
- Setter macros encode power-mode, reserved-page-location, and media-status-report payloads.
- Prototypes expose firmware download, H2C sending, firmware reset, power/media/reserved-page/P2P commands, and C2H RA report handling.

## Control Flow
The header has no standalone flow. Its macros are expanded by `fw.c` when constructing firmware command buffers, and its enum values select which firmware behavior receives each H2C payload.

## Dependencies
- Uses endian conversion, `BIT`, `GENMASK`, and `u8p_replace_bits` macros from the kernel/rtlwifi include context.
- Function prototypes depend on `struct ieee80211_hw` and fixed-width integer types being available.

## Integration Points
- Included by `fw.c` for implementation and by `dm.c` for H2C RSSI-report command IDs.
- Power-save and media-status operations elsewhere in the driver call the prototypes in this header.
- Command IDs must match the firmware binary expected by the RTL8192EE hardware.

## Risks
- `H2C_92E_P2P_PS_OFFLOAD = 024` is an octal literal in C syntax; it equals decimal 20, which may be intentional but is easy to misread.
- `FW_PWR_STATE_ACTIVE` and `FW_PWR_STATE_RF_OFF` are defined twice with the same values; edits must keep duplicates consistent or remove them carefully.
- Some media-status setter macros refer to `__ph2ccmd` despite receiving `__cmd`, which would be hazardous if those macros are used.
- H2C IDs and bit fields are firmware ABI; changes require matching firmware support.

## Test/Build Signals
- Compile-time signal: macros used by `fw.c` must expand correctly and prototypes must match implementations.
- Runtime signal: firmware accepts H2C commands, enters/exits power-save modes, and handles reserved-page/P2P commands without mailbox errors.
