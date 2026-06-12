# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8723b2ant.c

## Purpose

This file implements the Realtek RTL8723B two-antenna Bluetooth/WiFi coexistence policy. It receives coexistence lifecycle notifications, parses Bluetooth C2H status reports, classifies active Bluetooth profiles, and programs firmware H2C commands plus hardware PTA/coexistence registers so WiFi and Bluetooth can share 2.4 GHz operation.

## Important APIs/Data Structures

- `glcoex_dm_8723b_2ant` / `coex_dm` hold desired and previous coexistence mechanism state, including PS-TDMA parameters, coexistence table values, firmware DAC swing, BT power reduction, low-penalty rate adaptation, LPS/RPWM values, current algorithm, and antenna-switch thresholds.
- `glcoex_sta_8723b_2ant` / `coex_sta` hold observed station state, including BT link/profile flags, IPS/LPS flags, high/low priority counters, BT RSSI, C2H payload history, scan AP count, CRC counters, forced LPS state, and A2DP bit pool.
- Public entry points are the `ex_btc8723b2ant_*` callbacks: hardware initialization, power-on setup, pre-firmware setup, coexistence DM initialization, IPS/LPS/scan/connect/media/special-packet/BT-info/halt/PNP/periodic notifications, and debug display.
- Core policy helpers include `btc8723b2ant_action_algorithm()`, `btc8723b2ant_run_coexist_mechanism()`, `btc8723b2ant_is_common_action()`, and profile-specific actions such as `btc8723b2ant_action_sco()`, `btc8723b2ant_action_hid()`, `btc8723b2ant_action_a2dp()`, and PAN/HID/A2DP combinations.
- Low-level programming helpers wrap hardware and firmware control: `btc8723b2ant_ps_tdma()`, `btc8723b2ant_coex_table_with_type()`, `btc8723b2ant_set_ant_path()`, `btc8723b2ant_ignore_wlan_act()`, `btc8723b2ant_fw_dac_swing_lvl()`, `btc8723b2ant_dec_bt_pwr()`, and `btc8723b2ant_power_save_state()`.

## Control Flow

- Initialization starts in `ex_btc8723b2ant_init_hwconfig()`, which backs up RF register state, configures PTA/antenna path registers, initializes coexistence table type 0, enables counter statistics, and marks two-antenna auto report support. `ex_btc8723b2ant_power_on_setting()` and `ex_btc8723b2ant_pre_load_firmware()` prepare early GPIO/register state before normal coexistence operation.
- `ex_btc8723b2ant_init_coex_dm()` resets coexistence table, power-save state, PS-TDMA, DAC swing, BT power reduction, software mechanism state, and pop-event accounting.
- BT C2H messages enter through `ex_btc8723b2ant_bt_info_notify()`. The handler records the raw payload by source, extracts retry count, BT RSSI, extended info, remote-name request state, A2DP bit pool, inquiry/page state, and profile bits, updates `btcoexist->bt_link_info`, classifies `coex_dm->bt_status`, publishes BT-busy and limited-DIG flags through `btc_set`, then invokes `btc8723b2ant_run_coexist_mechanism()`.
- The coexistence runner exits early for manual control or IPS, prioritizes BT inquiry/page scans, WiFi scan/link/roam, and multi-port/P2P status, then chooses a Bluetooth profile algorithm. Common idle/nonconnected cases turn mechanisms off or use simple tables; busy combinations dispatch to profile-specific actions.
- Profile actions combine RSSI hysteresis, WiFi bandwidth, AP count, A2DP bit-pool data, and BT role to choose coex table type, PS-TDMA case, BT power reduction level, firmware DAC swing level, RF register mask, low-penalty RA state, and LPS/RPWM policy.
- Periodic work in `ex_btc8723b2ant_periodical()` queries BT info if auto reports are unavailable; otherwise it samples BT/WiFi counters and reruns coexistence when WiFi status or TDMA auto-adjust state changes.

## Dependencies

- The file includes `halbt_precomp.h`, which supplies the Realtek coexistence framework types and constants used here, including `struct btc_coexist`, `struct btc_bt_link_info`, `struct rtl_priv`, `BTC_GET_*`, `BTC_SET_*`, `BTC_PS_*`, antenna constants, and RSSI macros.
- All hardware access is indirect through `struct btc_coexist` callbacks such as `btc_read_1byte`, `btc_read_4byte`, `btc_write_1byte`, `btc_write_4byte`, `btc_write_1byte_bitmask`, `btc_set_rf_reg`, `btc_get_rf_reg`, `btc_fill_h2c`, `btc_get`, `btc_set`, and debug display helpers.
- Firmware contracts are encoded as H2C command IDs and payloads, especially `0x60` for PS-TDMA, `0x61` for BT info query, `0x62` for BT power reduction, `0x63` for ignore WLAN activity, `0x64` for DAC swing, `0x65` for antenna inverse/switch type, `0x66` for WiFi channel info, `0x68` for BT auto report, `0x69` for retry penalty, and `0x6e` for GNT_BT control on newer firmware.
- Hardware contracts are encoded as register writes to PTA/coex and antenna registers such as `0x6c0`, `0x6c4`, `0x6c8`, `0x6cc`, `0x765`, `0x76e`, `0x778`, `0x790`, `0x92c`, `0x930`, `0x944`, `0x948`, and RF path A register `0x1`.

## Integration Points

- The file is integrated by the rtlwifi BT coexistence dispatcher through the exported `ex_btc8723b2ant_*` callbacks declared in the paired header.
- WiFi state enters through notification callbacks and `btc_get` queries for connection, scan, link, roam, RSSI, bandwidth, channel, AP count, traffic direction, firmware version, P2P/multi-port status, HS mode, and MP mode.
- Bluetooth state enters through firmware C2H reports and is reflected back into `btcoexist->bt_link_info`, BT busy flags, BT limited DIG flags, BT TX/RX mask behavior, and optional BT auto-report state.
- Debug integration is provided by `ex_btc8723b2ant_display_coex_info()`, which emits seq-file diagnostics for versioning, WiFi/BT state, software and firmware mechanisms, hardware registers, false alarm counters, coexistence tables, and priority counters.
- Power management integration is handled by IPS, LPS, halt, and PNP callbacks, which switch antenna ownership, ignore WLAN activity when needed, reset state on wake, and restore channel notifications on BT reset hints.

## Risks

- The policy depends on magic register values, H2C payload bytes, and firmware-version gates. A wrong table/type or byte sequence can silently degrade voice, A2DP, PAN, or WiFi throughput rather than causing a build failure.
- State-change suppression uses many `pre_*` versus `cur_*` fields. If callers change hardware out of band or a previous state is stale after suspend/reset, normal execution may skip a needed reprogramming unless `FORCE_EXEC` is used.
- `btc8723b2ant_tdma_duration_adjust()` uses static counters shared across invocations, so behavior is history-dependent and not scoped per adapter instance in this file.
- BT profile inference is partly heuristic, including HID inference from high-priority packet counters and A2DP bit-pool dependent TDMA adjustment. Misclassification can select the wrong profile action.
- The two-antenna to 1.5-antenna translation changes TDMA type when WiFi or BT RSSI is low, which makes actual H2C payloads differ from the nominal action case.
- `mdelay(30)` in DAC swing programming is blocking and can affect notification latency if called in sensitive paths.

## Test/Build Signals

- Build signal: successful compilation requires this C file to match the prototypes and structures in `halbtc8723b2ant.h` and the coexistence framework APIs from `halbt_precomp.h`.
- Runtime signal: `ex_btc8723b2ant_display_coex_info()` should show coherent `CoexVer`, WiFi channel info H2C data, BT profile flags, PS-TDMA case, coexistence table registers, and priority counters.
- Firmware signal: BT info C2H counters should increase after `btc8723b2ant_query_bt_info()` or auto reporting, and H2C writes for commands `0x60`, `0x61`, `0x63`, `0x66`, and related commands should appear in debug traces.
- Behavioral signal: scan/link/roam notifications should force link-process coexistence behavior; media connect on 2.4 GHz should send channel info; IPS leave and PNP wake should reinitialize hardware and query BT info.
- Regression signal: symptoms from this file are likely RF behavior changes, such as broken scan results, A2DP clicks, HID lag, poor SCO voice quality, unexpected WiFi LPS forcing, or missing BT traffic-busy transitions.
