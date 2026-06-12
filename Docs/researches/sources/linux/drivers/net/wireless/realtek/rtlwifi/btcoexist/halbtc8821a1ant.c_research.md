# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8821a1ant.c

## Purpose

This file implements the Realtek RTL8821A one-antenna Bluetooth/WiFi coexistence policy. It manages antenna ownership, PS-TDMA, PTA coexistence tables, WiFi transmit/receive limiting, power-save interaction, and BT profile classification for hardware where WiFi and Bluetooth must share a single antenna path.

## Important APIs/Data Structures

- `glcoex_dm_8821a_1ant` / `coex_dm` hold desired and previous coexistence decisions: ignore-WLAN-active state, PS-TDMA case and bytes, LPS/RPWM, low-penalty RA, coexistence table values, backup ARFR/retry/AMPDU settings, selected algorithm, WiFi channel info, RA mask, special packet ARP count, and error condition.
- `glcoex_sta_8821a_1ant` / `coex_sta` hold observed state: BT disabled/link/profile flags, IPS/LPS flags, special packet period, priority counters, BT RSSI, BT TX/RX mask, C2H payload history, inquiry/page flag, high-priority WiFi task flag, retry count, and BT extended info.
- Public callbacks are `ex_btc8821a1ant_*`: hardware initialization, coexistence DM initialization, IPS/LPS/scan/connect/media/special-packet/BT-info/halt/PNP/periodic notifications, debug display, and a declared debug-control hook.
- WiFi limiting helpers include `btc8821a1ant_limited_tx()`, `btc8821a1ant_update_ra_mask()`, `btc8821a1ant_auto_rate_fb_retry()`, `btc8821a1ant_retry_limit()`, `btc8821a1ant_ampdu_max_time()`, and `btc8821a1ant_limited_rx()`.
- Coexistence programming helpers include `btc8821a1ant_ps_tdma()`, `btc8821a1ant_set_fw_ps_tdma()`, `btc8821a1ant_coex_table_with_type()`, `btc8821a1ant_set_ant_path()`, `btc8821a1ant_ignore_wlan_act()`, `btc8821a1ant_power_save_state()`, and `btc8821a1ant_sw_mechanism()`.

## Control Flow

- `ex_btc8821a1ant_init_hwconfig()` delegates to `btc8821a1ant_init_hw_config()`, which sets initial antenna/PTA state, backs up WiFi rate-control registers, configures counter statistics, and handles WiFi-only initialization.
- `ex_btc8821a1ant_init_coex_dm()` clears `stop_coex_dm` and resets DM state through `btc8821a1ant_init_coex_dm()`, including initial power-save state, PS-TDMA, coex table, antenna path, limited TX/RX settings, and low-penalty RA.
- `ex_btc8821a1ant_bt_info_notify()` records C2H data, extracts retry count, BT RSSI, extended info, BT TX/RX mask, inquiry/page state, and profile bits, updates `btcoexist->bt_link_info`, normalizes `bt_info` for idle classification, sets BT-busy state, and invokes `btc8821a1ant_run_coexist_mechanism()`.
- `btc8821a1ant_run_coexist_mechanism()` guards manual control, stopped DM, IPS, BT disabled, and 5 GHz operation, then prioritizes multi-port/P2P, BT inquiry/page, HS mode, high-priority WiFi tasks, and common idle cases before dispatching to profile algorithms.
- Unlike the two-antenna 8723B file, several profile action functions are thin software-mechanism selectors, while the main runtime decisions are concentrated in WiFi-status actions such as not-connected scan, connected scan, connected special packet, connected idle/busy with ACL busy, and multi-port handling.
- Scan, connect, media-status, and special-packet callbacks actively run policy actions rather than only logging. They query BT info, set `wifi_is_high_pri_task`, manage ARP counts, limit aggregation for multi-port cases, and select scan/associate/special-packet coexistence cases.
- 5 GHz operation goes through `btc8821a1ant_coex_under_5g()`, which restores native WiFi power save, makes BT ignore WLAN activity, disables normal 2.4 GHz coexistence TDMA with type 10, resets coex table type 0, and removes TX/RX limits.

## Dependencies

- The file includes `halbt_precomp.h` for Realtek coexistence framework definitions, kernel types, constants, RSSI macros, debug helpers, and notification values.
- Hardware and firmware access is performed through `struct btc_coexist` callbacks: `btc_get`, `btc_set`, `btc_read_*`, `btc_write_*`, `btc_write_*_bitmask`, `btc_fill_h2c`, `btc_set_bt_reg`, `btc_set_rf_reg`, and debug display helpers.
- Firmware contracts are embedded in H2C IDs and payload bytes: `0x60` for PS-TDMA, `0x61` for BT info query, `0x63` for ignore WLAN activity, `0x65` for antenna inverse/switch info, `0x66` for WiFi channel info, and `0x69` for retry penalty.
- Hardware contracts include coexistence table registers `0x6c0`, `0x6c4`, `0x6c8`, `0x6cc`, PTA/counter register `0x76e`, GNT/antenna register `0x765`, priority counters `0x770` and `0x774`, antenna control registers `0x4c`, `0xcb4`, `0xcb7`, and WiFi rate-control registers `0x430`, `0x434`, `0x42a`, and `0x456`.

## Integration Points

- The exported `ex_btc8821a1ant_*` functions are the chip-specific hook surface used by rtlwifi coexistence dispatch code.
- WiFi state is pulled through `btc_get` calls for connection, scan/link/roam, 5 GHz status, AP mode, HS mode, multi-link status, WiFi bandwidth/channel, B-mode, busy state, RSSI, traffic direction, and firmware/patch versions.
- Bluetooth state is supplied by C2H BT info payloads and is reflected into `btcoexist->bt_link_info`, BT busy state, BT TX/RX mask, BT RF register writes, and coexistence algorithm selection.
- WiFi rate and aggregation controls integrate with the broader WiFi driver through `BTC_SET_ACT_UPDATE_RAMASK`, aggregation-control setters, LPS/RPWM setters, and enter/leave LPS actions.
- `ex_btc8821a1ant_display_coex_info()` provides seq-file diagnostics for versions, WiFi channel state, BT profile state, C2H history, power-save state, software and firmware mechanisms, hardware registers, and priority counters.

## Risks

- Single-antenna coexistence is sensitive to antenna path transitions. Mistimed `BTC_ANT_PATH_WIFI`, `BTC_ANT_PATH_BT`, or `BTC_ANT_PATH_PTA` programming can break scan, association, or BT traffic.
- `stop_coex_dm`, `manual_control`, `under_ips`, `bt_disabled`, and 5 GHz early returns are repeated across callbacks; missing one guard in a changed path could reprogram coexistence while it should be inactive.
- The file backs up WiFi rate-control registers and later restores them. Incorrect backup timing or type selection can leave ARFR, retry limit, AMPDU time, or RA mask in a restricted state.
- The BT TX/RX mask path writes BT RF register `0x3c` when firmware reports an unexpected mask. That is a direct BT-side hardware intervention and depends on the C2H status being trustworthy.
- Special packet handling treats DHCP/EAPOL/ARP as high-priority WiFi tasks and suppresses repeated ARP handling after a count threshold. Changes here can affect connection setup reliability.
- Header/API drift risk exists because the header declares `ex_btc8821a1ant_pnp_notify()` twice and declares `ex_btc8821a1ant_dbg_control()`, while this file provides the main notification implementations visible here.

## Test/Build Signals

- Build signal: successful compilation verifies that all `ex_btc8821a1ant_*` definitions match the paired header and coexistence framework function-pointer API.
- Runtime signal: debug display should show valid coexistence version, WiFi channel H2C bytes, BT C2H counters by source, BT profile flags, PS-TDMA bytes, coex table registers, antenna registers, RA/ARFR/retry/AMPDU state, and priority counters.
- Firmware signal: C2H BT info should arrive after query H2C `0x61`; media connect on 2.4 GHz should emit H2C `0x66`; active coexistence should update H2C `0x60` PS-TDMA bytes.
- Behavioral signal: scan/connect/special-packet notifications should change `wifi_is_high_pri_task` and select scan or special-packet actions; PNP sleep should stop coexistence DM and move antenna path to BT; PNP wake should reinitialize and query BT info.
- Regression signal: likely failures are no scan results, failed association, DHCP/EAPOL/ARP stalls, A2DP stutter, HID lag, PAN throughput collapse, incorrect behavior under 5 GHz, or WiFi rate-control restrictions that remain after coexistence should be idle.
