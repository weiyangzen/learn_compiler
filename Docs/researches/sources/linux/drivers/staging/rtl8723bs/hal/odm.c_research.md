# Research: sources/linux/drivers/staging/rtl8723bs/hal/odm.c

## Purpose
Implements the central ODM dynamic-management coordinator: common info setup/update, rate adaptive mask decisions, RSSI monitoring, TX power tracking setup/checks, and the per-watchdog execution sequence.

## Important APIs/Data Structures
Important exports are `ODM_Get_Rate_Bitmap`, `ODM_RAStateCheck`, `odm_TXPowerTrackingInit`, `ODM_TXPowerTrackingCheck`, `ODM_DMInit`, `ODM_DMWatchdog`, `ODM_CmnInfoInit`, `ODM_CmnInfoHook`, `ODM_CmnInfoPtrArrayHook`, and `ODM_CmnInfoUpdate`. Core state is `struct dm_odm_t`, with nested `odm_rate_adaptive`, `ra_t`, `swat_t`, `odm_rf_cal_t`, and station pointers.

## Control Flow
`ODM_DMInit` initializes common self-state and all enabled mechanisms. `ODM_DMWatchdog` updates common state, reads false-alarm and NHM counters, updates RSSI, selects normal DIG or LPS DIG, applies adaptivity and CCK packet detection, then if not in power saving updates RA masks, EDCA turbo, CFO tracking, and TX power tracking. Common-info APIs either store fixed values, hook live pointers, hook station entries, or update dynamic scalar state.

## Dependencies
Includes `odm_precomp.h` and calls functions from the listed ODM component files plus PHY/RF calibration functions such as `ODM_TXPowerTrackingCallback_ThermalMeter` and `ODM_ClearTxPowerTrackingState`.

## Integration Points
`rtl8723b_dm.c` initializes and updates common info. RA changes flow back to `rtw_hal_update_ra_mask`; RSSI reporting can trigger `rtl8723b_set_rssi_cmd`.

## Risks
Many mechanisms rely on hooked pointers being initialized before the watchdog runs. Station array indexes are trusted. Power-saving return skips RA, EDCA, CFO, and TX power tracking.

## Test/Build Signals
Build should confirm all component declarations are visible through `odm_precomp.h`. Runtime signals include stable watchdog operation, expected RSSI minimum updates, RA mask changes at threshold crossings, and periodic thermal-meter TX power tracking.
