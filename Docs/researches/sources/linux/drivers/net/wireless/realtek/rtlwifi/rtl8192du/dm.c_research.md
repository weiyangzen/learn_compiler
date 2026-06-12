# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192du/dm.c

## Purpose
`dm.c` implements RTL8192DU USB dynamic-management hooks. It initializes shared dynamic mechanisms, reports received signal strength to firmware or registers, runs watchdog-time maintenance, and applies a 1R CCA power-saving mode on 5 GHz single-MAC/single-PHY configurations.

## Important APIs and Data Structures
The exported APIs are `rtl92du_dm_init()` and `rtl92du_dm_watchdog()`. Static helpers are `rtl92du_dm_init_1r_cca()`, `rtl92du_dm_1r_cca()`, and `rtl92du_dm_pwdb_monitor()`. Key state lives in `rtlpriv->dm`, `rtlpriv->dm_digtable`, `rtlpriv->dm_pstable`, `rtlhal->macphymode`, `rtlhal->current_bandtype`, and `rtlpriv->phy.rf_type`.

## Control Flow
Initialization sets driver-controlled DM mode, initializes DIG with a starting gain, sets DIG min/max thresholds, initializes EDCA turbo, initializes 1R CCA state to `CCA_MAX`, initializes rate-adaptive masks, and initializes TX power tracking.

The watchdog exits early unless RF is on and no RF-change operation is in progress. It then reports PWDB/RSSI, updates false-alarm counters, computes minimum RSSI, runs DIG, checks thermal TX power tracking, checks EDCA turbo, and finally updates 1R CCA. The CCA logic only applies in single-MAC/single-PHY 5 GHz mode; it uses hysteresis around PWDB thresholds 35 and 30 to switch between one receive path and two receive paths.

## Dependencies
This file includes rtlwifi core, shared RTL8192D register/definition/DM/FW headers, and local `dm.h`. It delegates most DM work to shared RTL8192D helpers and uses `rtl_set_bbreg()` for CCA path control. RSSI reporting uses `rtl92d_fill_h2c_cmd()` or direct register writes.

## Integration Points
The USB driver's ops table is expected to call `rtl92du_dm_init()` after hardware initialization and `rtl92du_dm_watchdog()` periodically. `hw.c` calls `rtl92du_dm_init()` at the end of `rtl92du_hw_init()`. Firmware RSSI reporting integrates through H2C command `H2C_RSSI_REPORT` when rate masks are driver-managed.

## Risks
The watchdog guard has placeholder local booleans for firmware power-save state, so changes should verify intended LPS interaction. The 1R CCA path writes different path-enable masks based on RF type; wrong masks reduce receive sensitivity or disable the wrong path. PWDB hysteresis prevents thrashing, so threshold changes can affect performance and power use.

## Test and Build Signals
Build success confirms shared DM helper symbols are available. Runtime signals include periodic watchdog execution only when RF is on, successful RSSI reports, stable DIG/EDCA behavior, and observable CCA path changes in 5 GHz high-signal conditions.
