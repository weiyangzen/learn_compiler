# Research: sources/linux/drivers/net/wireless/realtek/rtw88/coex.h

## Purpose

`coex.h` declares the Bluetooth/Wi-Fi coexistence interface for `rtw88`. It defines coexistence constants, firmware response parsers, notification enums, table/TDMA/RF parameter structures, chip-op wrappers, workqueue entry points, lifecycle APIs, and debug display APIs used by `coex.c` and the rest of the driver.

The header is the public contract for events such as IPS/LPS, scan, connect, media status, Bluetooth info C2H notifications, HID info notifications, Wi-Fi firmware debug notifications, and periodic status checks.

## Important APIs and Data Structures

- Timing and control constants include `COEX_REQUEST_TIMEOUT`, `COEX_MIN_DELAY`, `COEX_RFK_TIMEOUT`, TDMA timer types, H2C 0x69 opcodes, and scoreboard bits.
- RSSI macros `COEX_RSSI_HIGH`, `COEX_RSSI_MEDIUM`, and `COEX_RSSI_LOW` normalize steady and transition RSSI states.
- Firmware response macros extract BT supported version, supported features, patch version, register values, and scan type from little-endian payloads.
- Notification enums define IPS, LPS, scan, switch-band, associate, media status, BT status, Wi-Fi throughput direction, and run reasons.
- Policy enums define antenna phase, LTE coexist table type, GNT setup state, external antenna switch position/control, coexistence algorithms, BT profile maps, Wi-Fi link modes, power-save type, indirect register type, PS-TDMA type, and BT RSSI type.
- `struct coex_table_para`, `struct coex_tdma_para`, `struct coex_5g_afh_map`, and `struct coex_rf_para` describe chip-provided coexistence tables, TDMA bytes, 5 GHz AFH mapping, and RF power/gain adjustments.
- Inline chip wrappers call `rtwdev->chip->ops` for init, antenna switch, grant setup/debug, RFE type, Wi-Fi TX power, and Wi-Fi RX gain.
- Public functions include indirect register access, scoreboard writes, BT info queries, work handlers, power/init settings, all notify handlers, HID list queries, status checks, and debugfs display.

## Control Flow

The header supports an event-driven coexistence flow:

1. Core driver events call notify APIs such as `rtw_coex_scan_notify`, `rtw_coex_connect_notify`, `rtw_coex_media_status_notify`, and power-save notifications.
2. Firmware C2H paths call `rtw_coex_bt_info_notify`, `rtw_coex_bt_hid_info_notify`, or `rtw_coex_wl_fwdbginfo_notify`.
3. These implementations in `coex.c` update `rtwdev->coex` state and run the coexistence decision engine.
4. Decision results are applied through chip operations, firmware H2C commands, hardware register writes, TDMA tables, PTA tables, and scoreboard bits.
5. Delayed work functions declared here clear temporary states and re-run coexistence after transient scan/connect/BT events.

## Dependencies

- Depends on `struct rtw_dev`, `struct sk_buff`, `struct work_struct`, and `struct seq_file`.
- Depends on chip operation callbacks under `rtwdev->chip->ops`; inline wrappers assume those callbacks are present.
- Uses kernel bit helpers (`BIT`, `GENMASK`, `GENMASK_ULL`, `le64_get_bits`) and time conversion (`msecs_to_jiffies`).
- Depends on `rtwdev->efuse.btcoex` and chip ID checks for helper decisions such as active BT info polling on RTL8821A.

## Integration Points

- Included by `coex.c` and other `rtw88` core files that need to issue coexistence notifications.
- Chip-specific files provide coexistence tables and operation callbacks consumed through this header.
- Firmware integration uses BT/Wi-Fi control H2C commands and C2H response parsing helpers.
- mac80211 integration appears through notify APIs called during scan, association, media, power-save, and delayed work paths.
- Debugfs integration uses `rtw_coex_display_coex_info`.

## Risks

- Inline wrappers do not null-check individual chip op callbacks, unlike some beamforming wrappers. Chips using this interface must provide all required coexistence ops.
- Firmware response macros cast payload pointers to `__le64 *`; callers must provide sufficiently long and suitably accessible buffers.
- Many enum values are protocol-level contracts with firmware and chip tables; changing values can break H2C/C2H interpretation.
- Notification types are plain `u8`; callers can pass invalid values unless validated in implementation.
- Table and TDMA structures carry raw hardware/firmware policy bytes, so semantic errors may compile cleanly but degrade coexistence behavior.

## Test and Build Signals

- Build signal: all users of `coex.h` compile with matching prototypes and chip operation members.
- Runtime signals include successful initialization with and without BT coexistence efuse enabled, stable scan/connect behavior on 2.4 GHz and 5 GHz, and correct BT info query/response handling.
- Debugfs coexistence display should compile and run when `CONFIG_RTW88_DEBUGFS` is enabled.
- HID and RTL8821A active-query paths need firmware-event testing because they are driven by C2H notifications and delayed work.

