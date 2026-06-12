# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hal_bt_coexist.c

## Purpose
This file provides shared RTL8723AE Bluetooth coexistence helpers: Wi-Fi state classification, RSSI hysteresis state machines, RSSI retrieval, firmware balance commands, AGC/BB backoff toggles, all-off wrappers, and simple coexistence-state queries.

## Important APIs/Data Structures
- Public APIs include `_rtl8723_dm_bt_check_wifi_state`, RSSI state checkers, `rtl8723e_dm_bt_get_rx_ss`, `rtl8723e_dm_bt_balance`, `rtl8723e_dm_bt_agc_table`, `rtl8723e_dm_bt_bb_back_off_level`, all-off functions, `rtl8723e_btdm_coex_all_off`, state-change checks, and Wi-Fi uplink checks.
- The code manipulates `rtlpriv->btcoexist.cstate`, `cstate_h`, previous states, RSSI state fields, and all-off flags.
- It uses state bits and thresholds from `hal_bt_coexist.h` plus firmware H2C delivery through `fw.h`.

## Control Flow
Wi-Fi state checking sets/clears coexistence bits based on busy traffic, uplink/downlink direction, wireless mode, bandwidth, and a file-local `bt_operation_on` flag. RSSI checkers implement two- or three-level hysteresis using previous RSSI state and tolerance, updating coexistence state bits. Balance and AGC/backoff functions write H2C commands or BB/RF registers, marking coexistence as active when non-default settings are applied. All-off wrappers avoid repeated work by checking cached flags and then delegate chip-specific reset functions in `hal_btc.c`.

## Dependencies
The file depends on `hal_bt_coexist.h`, PCI helpers, DM, firmware, PHY, register definitions, and `hal_btc.h` for chip-specific all-off implementations.

## Integration Points
`dm.c` invokes `rtl8723e_dm_bt_coexist`, which initializes BT coexistence and then calls the policy engine in `hal_btc.c`; that engine calls these helpers for RSSI classification and mechanism programming. Firmware H2C commands sent here use `rtl8723e_fill_h2c_cmd`.

## Risks
State is tracked through bitfields and previous-state variables; missing a clear can preserve stale coexistence policy. `bt_operation_on` is file-local and only influences state classification if changed in this file. AGC and BB backoff functions write magic hardware values, so wrong mode selection can degrade Wi-Fi sensitivity.

## Test/Build Signals
Build success checks cross-symbols with `hal_btc.c` and `fw.c`. Runtime signals include expected coexistence debug logs, H2C balance commands, RF/BB settings reverting on all-off, and stable Wi-Fi RSSI/throughput during Bluetooth activity.
