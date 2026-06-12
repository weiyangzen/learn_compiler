# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/dm.c

## Purpose
This file implements RTL8192CU dynamic transmit-power adjustment. It reduces or restores transmit power based on received-signal strength and dynamic-management state.

## Important APIs/Data Structures
The exported API is `rtl92cu_dm_dynamic_txpower`. It reads `rtlpriv->dm.dynamic_txpower_enable`, `dm_flag`, `entry_min_undec_sm_pwdb`, `undec_sm_pwdb`, `dynamic_txhighpower_lvl`, and `last_dtp_lvl`, plus MAC link state and opmode. It calls `rtl92c_phy_set_txpower_level`, `dm_restorepowerindex`, and `dm_writepowerindex`.

## Control Flow
The function exits early when dynamic TX power is disabled or high-power management is disabled. It chooses a PWDB source based on linked/adhoc/extension-port state, compares it with near-field thresholds, updates the high-power level, and only rewrites TX power when the level changed since the previous watchdog pass.

## Dependencies
The file depends on rtlwifi base state, RTL8192CU definitions, PHY declarations, and the shared CE DM declarations included by `dm.h`. Thresholds and TX power level enums come from the shared driver headers.

## Integration Points
`sw.c` registers this function as `.dm_dynamic_txpower` in `rtl8192cu_hal_ops`. The shared RTL8192C DM watchdog can call it, while RF power programming in `rf.c` also honors `dynamic_txhighpower_lvl`.

## Risks
Bad PWDB smoothing or thresholds can over-throttle throughput near an AP or fail to reduce near-field power. The function writes power indexes only on level transitions, so stale `last_dtp_lvl` state can suppress needed updates.

## Test/Build Signals
Build coverage comes from RTL8192CU DM registration. Runtime signals include watchdog execution, TX power changes when RSSI crosses thresholds, restoration after RSSI falls, and no power-index writes when dynamic TX power is disabled.
