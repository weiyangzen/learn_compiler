# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/fw.h

## Purpose
`fw.h` defines the RTL8188EE firmware protocol constants and public firmware-control API. It covers firmware image layout, firmware-ready polling, power-save state bit encodings, H2C command IDs, command payload lengths, and helper macros/inline setters for packing H2C payloads.

## Important APIs and Data Structures
- Public firmware functions declared here are implemented in `fw.c`: firmware download/reset, raw H2C send, power-mode command, join-BSS report, AP offload, reserved-page upload, and P2P power-save offload.
- `enum rtl8188e_h2c_cmd` names firmware command IDs for reserved pages, join reports, scan/keep-alive, AP offload, power mode, P2P, WoWLAN/AOAC, rate mask, and selective suspend.
- `FW_PS_*` macros encode firmware RPWM/CPWM power states, clock-on/off state, ACK/toggle bits, and low-power predicates.
- Payload packing helpers include power-mode setters, join-BSS/reserved-page location macros, AP-offload macros, and WoWLAN macros.

## Control Flow
- This header has no runtime logic beyond inline byte-packing helpers.
- Its command IDs and payload lengths determine which H2C mailbox registers `fw.c` writes and how `hw.c` maps `HW_VAR_*` requests into firmware commands.

## Dependencies
- Uses kernel bit macros and little-endian helpers such as `BIT()`, `GENMASK()`, `SET_BITS_TO_LE_1BYTE()`, `u8p_replace_bits()`, and `le16_to_cpu()`.
- Assumes `struct rtlwifi_firmware_header`, `struct ieee80211_hw`, and rtlwifi power-mode constants are available from including translation units.

## Integration Points
- Included by `fw.c`, `hw.c`, and `dm.c`.
- `hw.c` consumes the power-state encodings for firmware low-power clock switching and RPWM writes.
- `fw.c` uses H2C lengths and setters to build validated command payloads.

## Risks
- `FW_PWR_STATE_ACTIVE` and `FW_PWR_STATE_RF_OFF` are defined twice, increasing maintenance risk if one copy changes.
- `H2C_88E_P2P_PS_OFFLOAD = 024` is an octal literal in C; it equals decimal 20, which may be intentional but is visually easy to misread.
- Several WoWLAN/AOAC definitions are conditional on `USE_OLD_WOWLAN_DEBUG_FW`, so changing that macro changes command numbering and payload lengths.

## Test/Build Signals
- Build warnings around duplicate macros or enum literal interpretation would be relevant.
- Firmware command interoperability is the main runtime signal: failed H2C commands, LPS transition failures, or reserved-page rejection point back to this protocol contract.
