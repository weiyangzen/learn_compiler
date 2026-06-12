# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/fw.h

## Purpose

`fw.h` defines the firmware-facing contract for the RTL8821AE/RTL8812AE driver. It provides firmware image limits, firmware-header signature checks, H2C command IDs and command lengths, firmware power-save state bits, bitfield-packing helpers for H2C payloads, reserved-page location helpers, and public prototypes implemented by `fw.c`.

## Important APIs and Data Structures

- Firmware layout constants include `FW_8821AE_SIZE`, `FW_8821AE_START_ADDRESS`, `FW_8821AE_END_ADDRESS`, `FW_8821AE_PAGE_SIZE`, `FW_8821AE_POLLING_DELAY`, and `FW_8821AE_POLLING_TIMEOUT_COUNT`.
- Firmware-header checks are provided by `IS_FW_HEADER_EXIST_8812(_pfwhdr)` and `IS_FW_HEADER_EXIST_8821(_pfwhdr)`, which inspect little-endian `signature` values in `struct rtlwifi_firmware_header`.
- H2C command lengths include reserved-page, power-mode, AP offload, WoWLAN, keep-alive, remote-wake, AOAC global-info, AOAC reserved-page, and disconnect-decision payload sizes.
- Firmware power-save bits model RPWM/CPWM and hardware state: `FW_PS_GO_ON`, `FW_PS_TX_NULL`, `FW_PS_RF_ON`, `FW_PS_REGISTER_ACTIVE`, `FW_PS_DPS`, `FW_PS_RF_OFF`, `FW_PS_ALL_ON`, `FW_PS_ST_ACTIVE`, interrupt-mask bits, ACK/toggle bits, clock on/off values, state masks, and helpers such as `FW_PS_STATE()`, `FW_PS_IS_ACK()`, `FW_PS_IS_RF_ON()`, and `IS_IN_LOW_POWER_STATE_8821AE()`.
- `enum rtl8821a_h2c_cmd` enumerates command IDs used by firmware: reserved-page location, media status report, scan, keep-alive, disconnect decision, init/AP/beacon/probe-response offloads, power mode and power-save tuning, P2P power save, WoWLAN, remote wake, AOAC, RSSI report, RA mask, selective suspend, PSD result, and CTWindow command IDs.
- H2C bit-packing macros write payload bytes and bitfields for WoWLAN, power mode, reserved-page locations, media status, AP offload, keep-alive, remote wake, AOAC global info, AOAC reserved-page locations, and disconnect decision control.
- Public functions cover firmware download, optional WoWLAN firmware redownload, raw H2C submission, firmware self-reset, power mode, media status, AP offload, reserved pages for both chip families, P2P offload, WoWLAN/remote wake/keep-alive/disconnect/AOAC commands, and C2H RA report handling.

## Control Flow

The header does not execute logic, but it defines the values used by `fw.c` control flows. Firmware download uses the layout constants to page-write an image and poll `REG_MCUFWDL` readiness. H2C submission uses the command IDs and lengths to build mailbox payloads that are later serialized by `rtl8821ae_fill_h2c_cmd()`.

Power-save flow is represented through both state masks and command payload setters. `rtl8821ae_set_fw_pwrmode_cmd()` uses `SET_H2CCMD_PWRMODE_PARM_*` macros to encode mode, RLBM, smart PS, awake interval, UAPSD, power state, and extra byte 5. Other power-related flows use `SET_8812_H2CCMD_WOWLAN_*`, `SET_8812_H2CCMD_REMOTE_WAKE_CTRL_*`, `SET_8812_H2CCMD_KEEP_ALIVE_*`, and `SET_8812_H2CCMD_DISCONNECT_DECISION_CTRL_*`.

Reserved-page control is split between normal LPS locations and AOAC locations. `SET_H2CCMD_RSVDPAGE_LOC_*` macros fill the basic five-byte payload, while `SET_8821AE_H2CCMD_AOAC_RSVDPAGE_LOC_*` macros fill locations for remote wake, ARP response, neighbor advertisement, GTK response/info, and GTK extended memory.

## Dependencies

The header includes `def.h` and expects broader kernel/rtlwifi definitions for integer aliases, `BIT()`, `GENMASK()`, `u8p_replace_bits()`, `le16_to_cpu()`, `struct ieee80211_hw`, and firmware-header structures. The macros operate on raw byte buffers and assume the caller has allocated enough bytes for the selected command length.

The prototypes depend on power-save, WoWLAN, P2P, and firmware state stored in shared driver structures accessed by the implementation. The command IDs and bitfield helpers must match the firmware binary's mailbox protocol.

## Integration Points

- `fw.c` is the direct implementation and primary consumer of this header.
- `dm.c` includes `fw.h` to send RSSI H2C reports and to receive C2H rate-report integration through the firmware handler.
- Driver initialization code uses `rtl8821ae_download_fw()` and then enables H2C command flows through `rtlhal->fw_ready`.
- Power-management and WoWLAN paths use the H2C builders declared here to configure firmware LPS, remote wake, keep alive, AOAC, and disconnect checks.
- P2P paths use `rtl8821ae_set_p2p_ps_offload_cmd()` and related command IDs for CTWindow/NoA offload.

## Risks

- The macro `FW_PWR_STATE_ACTIVE` and `FW_PWR_STATE_RF_OFF` are defined twice with the same values. This is harmless if unchanged, but duplication increases maintenance risk.
- `H2C_8821AE_P2P_PS_OFFLOAD = 024` uses an octal-looking literal. Its value is decimal 20 (`0x14`), which may be intentional but is easy to misread.
- The H2C payload macros perform raw pointer arithmetic and byte writes with no bounds checks. Any mismatch between the command length constants and allocated buffers can corrupt memory.
- Some macros have names referring to `8812` even though they are used by 8821AE flows. This reflects shared firmware protocol, but it can obscure chip-specific assumptions.
- `SET_H2CCMD_AP_OFFLOAD_WAKEUP_EVT_RPT()` writes byte 3, while `H2C_8821AE_AP_OFFLOAD_LENGTH` is 3. The listed implementation does not use that macro, but any caller allocating exactly the defined length would overrun.
- The power-state helpers encode several historical chip families in the same header, so callers must choose the 8821AE-specific values rather than 92C aliases unless intentionally targeting a different firmware protocol.

## Test and Build Signals

Compile-time checks should cover duplicate macro warnings, include ordering, enum values, and all declared symbols. Unit-style validation, if available, should verify H2C byte layouts for every `SET_*` macro against expected payloads. Runtime validation should exercise firmware download, mailbox commands at each declared length, LPS mode transitions, WoWLAN and AOAC enablement, reserved-page location reporting, P2P offload state changes, and C2H RA report propagation into DM.
