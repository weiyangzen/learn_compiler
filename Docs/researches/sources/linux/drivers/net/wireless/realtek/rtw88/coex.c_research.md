# Research: sources/linux/drivers/net/wireless/realtek/rtw88/coex.c

## Purpose

`coex.c` implements the `rtw88` Bluetooth/Wi-Fi coexistence engine. It tracks Wi-Fi state, Bluetooth profiles, RSSI, traffic counters, HID metadata, firmware reports, scoreboard bits, TDMA state, PTA coexistence tables, antenna path policy, RF power/gain policy, and delayed transient states. Based on those inputs it selects coexistence actions for 2.4 GHz, 5 GHz, scan/connect, idle, inquiry/page, A2DP, HID, HFP, PAN, multi-profile, native LPS, and Wi-Fi-only cases.

The file is both a policy engine and a hardware/firmware programming layer. It sends firmware H2C commands, reads C2H responses, writes coexistence registers, updates LTE coexistence indirect registers, adjusts Wi-Fi TX behavior, and calls chip operation hooks for board-specific antenna/grant/RF controls.

## Important APIs and Data Structures

- Public lifecycle APIs: `rtw_coex_power_on_setting`, `rtw_coex_power_off_setting`, and `rtw_coex_init_hw_config`.
- Public event APIs: `rtw_coex_ips_notify`, `rtw_coex_lps_notify`, `rtw_coex_scan_notify`, `rtw_coex_switchband_notify`, `rtw_coex_connect_notify`, `rtw_coex_media_status_notify`, `rtw_coex_wl_status_change_notify`, and `rtw_coex_wl_status_check`.
- Firmware/C2H APIs: `rtw_coex_info_response`, `rtw_coex_query_bt_info`, `rtw_coex_bt_info_notify`, `rtw_coex_bt_hid_info_notify`, `rtw_coex_query_bt_hid_list`, and `rtw_coex_wl_fwdbginfo_notify`.
- Register/scoreboard APIs: `rtw_coex_read_indirect_reg`, `rtw_coex_write_indirect_reg`, and `rtw_coex_write_scbd`.
- Delayed work handlers: `rtw_coex_bt_relink_work`, `rtw_coex_bt_reenable_work`, `rtw_coex_defreeze_work`, `rtw_coex_wl_remain_work`, `rtw_coex_bt_remain_work`, `rtw_coex_wl_connecting_work`, `rtw_coex_bt_multi_link_remain_work`, and `rtw_coex_wl_ccklock_work`.
- Core state comes from `rtwdev->coex`: `stat` holds measured and decoded state, `dm` holds current decision state, `rfe` holds antenna/RFE details, and top-level flags include manual control, stop/freeze state, 5 GHz state, RF-off state, and freerun state.
- Chip-provided data under `rtwdev->chip` drives table, TDMA, RF parameter, RSSI tolerance, BLE HID, MIMO PS, scoreboard, LTE coexistence, and antenna policy behavior.

## Control Flow

Initialization flow:

1. `rtw_coex_power_on_setting` stops coexistence DM, enables BB access, monitors BT enable state, sets RFE type, routes antenna for power-on, applies an initial table, and enables grant debug.
2. `rtw_coex_init_hw_config` resets coexistence variables, records KT version, enables beacon function, sets RFE/init chip ops, marks high-priority Wi-Fi packet masks, sets antenna path for RF-off, Wi-Fi-only, or normal mode, writes scoreboard state, applies default table/TDMA, and queries BT info.

Event flow:

1. Notify functions update flags for IPS, LPS, scan, band switch, association, media connection, and high-priority scan/connect tasks.
2. Most notifications call `rtw_coex_run_coex` with a `COEX_RSN_*` reason.
3. `rtw_coex_run_coex` requires `rtwdev->mutex`, checks running/manual/stop/IPS/freeze conditions, updates Wi-Fi link info, monitors BT enablement, and chooses a coexistence action.
4. 5 GHz uses `rtw_coex_action_wl_under5g`. Single-port 2.4 GHz dispatches by BT disabled state, LPS, game HID, WHQL test, BT setup link, inquiry/page, idle, link-scan, connected, or not-connected state.
5. Connected Wi-Fi calls `rtw_coex_algorithm` to map BT profiles into HFP/HID/A2DP/PAN combinations, then invokes the matching action function.
6. Each action sets antenna path, RF parameters, coexistence table case, and TDMA case. Some actions enable 4-slot TDMA, table toggling, freerun, or special RF levels.
7. The exit path applies MIMO power-save policy, grant workaround, and Wi-Fi TX/AMPDU limiting.

Bluetooth info flow:

1. `rtw_coex_bt_info_notify` decodes the source nibble and handles special sources for BT IQK, BT scoreboard, H2C 0x60 echo, and WL firmware replies.
2. For valid BT info payloads it filters duplicates, updates raw byte snapshots, detects WHQL, inquiry/page, ACL busy, BLE/HID flags, retry/pop events, fix-2M, BT RSSI, setup-link, ignore-WLAN-action, multi-link, A2DP active/sink, HID slot/pair count, and bitpool.
3. It updates BT link profile state via `rtw_coex_update_bt_link_info` and reruns coexistence.
4. HID info notifications maintain a handle list and identify game controllers by vendor/name patterns; a change in game-HID state reruns coexistence.

Hardware and firmware programming flow:

1. `rtw_coex_table` chooses shared-antenna or non-shared-antenna table entries from chip data and writes `REG_BT_COEX_TABLE0`, `REG_BT_COEX_TABLE1`, and the break table.
2. `rtw_coex_tdma` chooses shared or non-shared TDMA byte sets, updates scoreboard TDMA state, and sends TDMA bytes to firmware.
3. `rtw_coex_set_ant_path` chooses chip antenna control and position based on phase, RFE, 5 GHz, RF-off, freerun, and shared-antenna state.
4. `rtw_coex_set_rf_para` applies Wi-Fi TX power, BT TX power, Wi-Fi RX gain, and BT RX gain adjustments.
5. Scoreboard writes communicate Wi-Fi state to BT firmware, while BT info C2H messages communicate BT state back to Wi-Fi.

## Dependencies

- Includes `main.h`, `coex.h`, `fw.h`, `ps.h`, `debug.h`, `reg.h`, and `phy.h`.
- Uses firmware helpers such as `rtw_fw_bt_wifi_control`, `rtw_fw_query_bt_info`, `rtw_fw_coex_tdma_type`, `rtw_fw_bt_ignore_wlan_action`, `rtw_fw_coex_query_hid_info`, and `rtw_fw_force_bt_tx_power`.
- Uses power-save helpers such as `rtw_leave_lps` and PHY helper `rtw_set_txrx_1ss`.
- Uses register helpers `rtw_read*`, `rtw_write*`, masks, set/clear helpers, and indirect LTE coexistence helpers.
- Uses mac80211 delayed work scheduling through `ieee80211_queue_delayed_work`, plus mutex locking around work handlers.
- Depends heavily on chip info fields and chip ops for tables, TDMA parameters, RFE setup, antenna switch, grant control, RF parameter ranges, and feature flags.

## Integration Points

- Built into `rtw88_core.o` by the Makefile.
- Called from power, scan, connection, media, firmware event, and periodic status paths elsewhere in `rtw88`.
- Exports indirect register access, scoreboard writes, BT info query, power/init functions, and work handlers.
- Integrates with debug output through `RTW_DBG_COEX` and with debugfs through `rtw_coex_display_coex_info` under `CONFIG_RTW88_DEBUGFS`.
- Integrates with firmware through H2C commands and C2H payload parsing.
- Integrates with chip-specific policy through `rtwdev->chip` table arrays and `coex_*` operation callbacks.

## Risks

- The decision tree is large and stateful; stale flags in `coex_stat` can route to an inappropriate action until delayed work clears them.
- Many action functions encode table and TDMA cases as numeric policy IDs. These must match chip table arrays and firmware expectations.
- `rtw_coex_run_coex` asserts the device mutex is held, but not every public function takes the lock itself. Callers must preserve locking discipline.
- Firmware payload parsing assumes expected lengths for many fields; invalid or short BT info is rejected only after some source-specific handling.
- Some local placeholders are hardcoded, such as `rf4ce_en = false`, `ap_enable = false`, and `ant_distance = 10`, which may limit feature coverage or board-specific tuning.
- Inline chip operations from `coex.h` are assumed to exist; missing chip hooks can crash at runtime.
- Register and firmware command writes usually lack readback or acknowledgment checks, so policy mistakes can be difficult to detect without debug logs.
- BT/Wi-Fi coexistence behavior is sensitive to traffic counters, RSSI thresholds, and chip-specific tolerances; small changes can cause user-visible throughput, latency, or scan/connect regressions.

## Test and Build Signals

- Build signal: `coex.o` is part of `rtw88_core-y`, so normal `RTW88_CORE` builds compile this file.
- Compile with `CONFIG_RTW88_DEBUGFS` to cover the coexistence info display helpers.
- Runtime coverage should include BT disabled, BT enabled idle, BT inquiry/page, A2DP, HID, HFP, PAN, multi-profile, BLE HID, game HID, scan, connect, disconnect, 2.4 GHz connected, and 5 GHz connected scenarios.
- Power-save testing should cover IPS enter/leave, LPS enable/disable, native LPS, and forced LPS-off PS-TDMA paths.
- Firmware-event testing should verify BT info C2H parsing, HID info query/notify, H2C 0x60 echo handling, scoreboard changes, and Wi-Fi firmware debug info.
- Performance signals include stable Wi-Fi throughput/latency during BT audio or HID traffic, successful 2.4 GHz scan/connect while BT is active, and no repeated coexistence table/TDMA churn in debug logs.

