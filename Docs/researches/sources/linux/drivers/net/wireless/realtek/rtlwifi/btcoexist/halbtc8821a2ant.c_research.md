# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8821a2ant.c

## Purpose

This file implements the RTL8821A two-antenna Bluetooth coexistence algorithm. It translates Wi-Fi state, Bluetooth C2H reports, RSSI thresholds, antenna configuration, and profile combinations into PTA coexistence tables, PS-TDMA H2C commands, firmware DAC/BT-power settings, LPS/RPWM requests, and selected software mechanisms.

## Important APIs/Data Structures

- The exported `ex_btc8821a2ant_*` functions are the chip-specific hooks called by the shared coexistence layer for hardware init, coexistence init, IPS/LPS/scan/connect/media/special-packet/BT-info/halt/PNP/periodic events, and debug display.
- `glcoex_dm_8821a_2ant` and `glcoex_sta_8821a_2ant` are file-global singleton state blocks. `coex_dm` stores current and previous mechanism decisions; `coex_sta` stores observed BT/Wi-Fi state and counters.
- RSSI hysteresis is centralized in `btc8821a2ant_bt_rssi_state()` and `btc8821a2ant_wifi_rssi_state()`, using the thresholds from the paired header.
- Firmware-facing helpers include `btc8821a2ant_set_fw_ps_tdma()`, `btc8821a2ant_set_fw_ignore_wlan_act()`, `btc8821a2ant_set_fw_dac_swing_lvl()`, and `btc8821a2ant_set_fw_dec_bt_pwr()`.
- Hardware/software policy helpers include `btc8821a2ant_coex_table_with_type()`, `btc8821a2ant_set_ant_path()`, `btc8821a2ant_limited_rx()`, `btc8821a2ant_low_penalty_ra()`, and `btc8821a2ant_dac_swing()`.

## Control Flow

- `ex_btc8821a2ant_init_hwconfig()` backs up RF state, configures antenna/PTA registers, initializes coexistence table type 0, enables counters, and leaves the antenna at Wi-Fi main by default.
- `ex_btc8821a2ant_bt_info_notify()` is the main reactive path. It records the C2H source payload, decodes profile bits for SCO/HID/A2DP/PAN/inquiry, derives BT busy/limited-DIG state, updates `bt_link_info`, and invokes `btc8821a2ant_run_coexist_mechanism()`.
- `btc8821a2ant_run_coexist_mechanism()` first exits for manual control, 5 GHz, IPS, inquiry/page, link/scan/roam, or multi-port Wi-Fi cases. Otherwise it selects an algorithm with `btc8821a2ant_action_algorithm()` and dispatches to profile-specific action functions.
- Profile actions such as `btc8821a2ant_action_sco()`, `btc8821a2ant_action_hid()`, `btc8821a2ant_action_a2dp()`, and mixed-profile variants choose coex tables, PS-TDMA cases, LPS mode, BT power reduction, DAC swing, RX aggregation settings, and low-penalty RA based on RSSI, bandwidth, and BT retry counters.
- `ex_btc8821a2ant_periodical()` monitors BT and Wi-Fi counters when auto reporting is disabled, detects Wi-Fi state changes, and reruns the coexistence mechanism as needed.

## Dependencies

- Includes `halbt_precomp.h`, which brings in the shared coexistence API, rtlwifi types, register helpers, and chip headers.
- Relies on `struct btc_coexist` callbacks for MMIO, BB/RF register access, H2C command submission, get/set state queries, and debug output.
- Depends on shared enums and constants from `halbtcoutsrc.h` and RTL8821A-specific bit definitions and state structures from `halbtc8821a2ant.h`.
- Uses rtlwifi debug, delay, and hardware helper behavior indirectly through the callback table.

## Integration Points

- `halbtcoutsrc.c` routes RTL8821 two-antenna lifecycle and notification events to this file.
- `rtl_btc.c` exposes these events to the wider rtlwifi driver through `struct rtl_btc_ops`.
- Firmware integration is through H2C command IDs such as `0x60` for PS-TDMA, `0x61` for BT info query, `0x62` for BT power, `0x63` for WLAN activity ignore, `0x64` for DAC swing, `0x65` for antenna inverse, and `0x66` for Wi-Fi channel info.
- Debugfs-style display flows through `ex_btc8821a2ant_display_coex_info()` and the shared `btc_disp_dbg_msg` callbacks.

## Risks

- The file uses process-wide static coexistence state, so multi-adapter behavior depends on higher layers binding only one active context.
- Large switch tables encode magic register values, TDMA byte sequences, and coex-table presets; small value changes can cause hard-to-debug RF coexistence regressions.
- Many helpers skip writes when previous and current state match. Incorrect cache state can suppress required recovery writes unless `FORCE_EXEC` is used.
- `btc8821a2ant_dac_swing()` uses `mdelay(30)`, which is sensitive to call context.
- BT C2H parsing assumes expected lengths and byte layouts from firmware; malformed or short payloads could leave stale coexistence state.

## Test/Build Signals

- Build signal: this file must compile with the btcoexist object set and resolve all `ex_btc8821a2ant_*` symbols declared by the header and referenced by `halbtcoutsrc.c`.
- Runtime signal: `ex_btc8821a2ant_display_coex_info()` should show changing BT info counters, PS-TDMA parameters, coex table type, RF/register values, and priority counters.
- Behavioral signal: scan, association, media connect/disconnect, IPS/LPS transitions, BT info C2H reports, and periodic polling should produce appropriate H2C commands and register writes.
- Regression signal: failures are likely to surface as poor 2.4 GHz throughput, broken A2DP/HID/SCO quality, stuck LPS, incorrect 5 GHz coexistence bypass, or stale `bt_busy`/limited-DIG flags.
