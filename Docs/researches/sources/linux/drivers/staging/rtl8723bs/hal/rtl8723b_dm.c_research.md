# Research: sources/linux/drivers/staging/rtl8723bs/hal/rtl8723b_dm.c

## Purpose
`rtl8723b_dm.c` adapts the common ODM dynamic-mechanism engine to RTL8723BS. It initializes ODM common info, hooks live driver state, runs the normal and LPS watchdog paths, and seeds DM private state.

## Important APIs/Data Structures
- `rtl8723b_init_dm_priv()` clears `struct dm_priv` and calls initial ODM common-info setup.
- `rtl8723b_InitHalDm()` sets DM flags, hooks dynamic pointers, and calls `ODM_DMInit()`.
- `rtl8723b_HalDmWatchDog()` updates link/BT state and calls `ODM_DMWatchdog()`.
- `rtl8723b_hal_dm_in_lps()` writes DIG and reports RSSI to firmware while in low power.
- `rtl8723b_HalDmWatchDog_in_LPS()` runs a reduced RSSI/DIG check and schedules `rtw_dm_in_lps_wk_cmd()` when IGI differs from RSSI by more than five.

## Control Flow
Initial common-info setup clears `dm_odm_t`, stores the adapter pointer, sets platform/interface/package/IC/fab/cut/customer fields, and initially enables only RF calibration and TX power tracking. Full DM init later expands `InitODMFlag` to DIG, RA mask, dynamic TX power, FA count, RSSI monitor, CCK PD, BB power save, CFO tracking, EDCA turbo, TX power tracking, and RF calibration; it also hooks traffic counters, wireless mode, channel, bandwidth, security, scan state, power-saving state, forced IGI/rate, and station pointer array slots. The normal watchdog requires hardware init, checks firmware RF-on state for RX FIFO monitoring, updates link/station/BT state, then calls the ODM watchdog. The LPS watchdog only updates RSSI and schedules a work command when needed.

## Dependencies
The file depends on `drv_types.h`, `rtl8723b_hal.h`, `hal_com_data`, `dm_priv`, MLME, power-control, BT coexistence helpers, ODM common-info APIs, DIG APIs, firmware RSSI command helpers, and station lookup helpers.

## Integration Points
`hal_intf.c` calls these routines from HAL DM init and watchdog wrappers. `odm.c` consumes the fields and pointer hooks established here. Firmware command code receives RSSI reports from LPS paths. Power-save code controls whether normal or LPS watchdog execution is used.

## Risks
`Update_ODM_ComInfo_8723b()` hooks `ODM_CMNINFO_MP_MODE` to a local stack variable `zero`; after the function returns, `pDM_Odm->mp_mode` points to invalid stack storage. The watchdog is guarded by `hw_init_completed`, but any missing hook before `ODM_DMWatchdog()` can still cause null pointer dereferences in ODM. The LPS path schedules work based on an RSSI/IGI delta heuristic, so stale RSSI can cause missed or extra updates.

## Test/Build Signals
Build requires ODM, BT coexistence, and firmware RSSI command symbols. Runtime signals include successful ODM initialization, populated pointer hooks, watchdog execution only after hardware init, RX FIFO checks while firmware is awake, BT-enabled updates, LPS RSSI reporting, and no invalid pointer use from the MP-mode hook.
