# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/fw.c

## Purpose
This file implements RTL8192EE firmware download, 8051 firmware reset, H2C command transport, firmware power-mode commands, reserved-page packet setup, P2P power-save offload, and C2H rate-adaptation report handling.

## Important APIs/Data Structures
- Firmware load path: `rtl92ee_download_fw()`, `_rtl92ee_enable_fw_download()`, `_rtl92ee_write_fw()`, and `_rtl92ee_fw_free_to_go()`.
- H2C command path: `rtl92ee_fill_h2c_cmd()`, `_rtl92ee_fill_h2c_command()`, and `_rtl92ee_check_fw_read_last_h2c()`.
- Runtime firmware controls: `rtl92ee_firmware_selfreset()`, `rtl92ee_set_fw_pwrmode_cmd()`, `rtl92ee_set_fw_media_status_rpt_cmd()`, `rtl92ee_set_fw_rsvdpagepkt()`, and `rtl92ee_set_p2p_ps_offload_cmd()`.
- C2H integration: `rtl92ee_c2h_ra_report_handler()` decodes firmware RA reports and calls DM fallback-rate programming.
- Uses `struct rtlwifi_firmware_header`, `struct rtl_hal`, `struct rtl_ps_ctl`, `struct rtl_mac`, `struct p2p_ps_offload_t`, and an in-file `reserved_page_packet` buffer.

## Control Flow
Firmware download starts by checking `rtlhal->pfirmware`, parsing an optional firmware header, resetting old firmware state if needed, enabling download mode, writing the firmware image page by page, disabling download mode, and polling checksum/ready bits. `_rtl92ee_fw_free_to_go()` sets ready bits, self-resets firmware, and waits for `WINTINI_RDY`.

H2C sends first check firmware readiness in `rtl92ee_fill_h2c_cmd()`, copy the command into an aligned temporary buffer, then enter `_rtl92ee_fill_h2c_command()`. That helper serializes access with `h2c_lock`, selects the current HME box, waits for firmware to consume the previous command, writes normal and optional extension box registers, advances the box index, and clears the in-progress flag.

Power-save commands build 7-byte H2C payloads from requested LPS mode, P2P state, and Bluetooth coexistence policy. Reserved-page setup patches template management frames with current MAC/BSSID/AID, sends the 1024-byte packet through `rtl_cmd_send_packet()`, then tells firmware page locations through H2C. P2P offload programs NoA/CTWindow registers and sends the offload structure as an H2C command.

## Dependencies
- Includes rtlwifi Wi-Fi/PCI/base/core/efuse headers and local `reg.h`, `def.h`, `fw.h`, and `dm.h`.
- Depends on firmware helpers `rtl_fill_dummy()`, `rtl_fw_page_write()`, `rtl_cmd_send_packet()`, and many register constants.
- Uses H2C command IDs and payload setter macros from `fw.h`.
- Calls `rtl92ee_dm_dynamic_arfb_select()` from `dm.c` for RA report handling.

## Integration Points
- The HAL software initialization path must load firmware into `rtlhal->pfirmware`/`fwsize` before `rtl92ee_download_fw()`.
- Dynamic management and power-save code call `rtl92ee_fill_h2c_cmd()` to report RSSI, power mode, media status, reserved pages, and P2P offload state.
- Bluetooth coexistence hooks can override LPS values and record power-mode H2C payloads.

## Risks
- H2C command lengths above seven bytes are unsupported by the switch and will not be encoded correctly.
- The H2C wait loop can give up if firmware does not clear the mailbox, silently dropping the command after debug logs.
- `reserved_page_packet` is a static mutable template patched at runtime; concurrent use across devices would need scrutiny.
- Firmware download assumes max eight 4 KiB pages and relies on polling constants; firmware image size/header errors can prevent readiness.
- P2P NoA programming writes raw registers and adjusts start times in a loop based on TSF, so malformed NoA values can cause bad offload timing.

## Test/Build Signals
- Build signal: firmware macros/prototypes in `fw.h` must match this implementation and all register constants must resolve.
- Runtime signals include successful firmware checksum and ready polling, no H2C timeout warnings, correct LPS transitions, valid reserved-page upload, and working P2P NoA/CTWindow offload.
- Firmware failure testing should cover missing firmware, malformed header, oversized firmware, RF-off H2C attempts, and mailbox saturation.
