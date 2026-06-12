# Research: sources/linux/drivers/staging/rtl8723bs/hal/rtl8723b_cmd.c

## Purpose
`rtl8723b_cmd.c` implements RTL8723B host-to-firmware command submission, firmware power-mode commands, rate/RSSI reporting, reserved-page packet construction/download, and BT coexistence reserved-page handling.

## Important APIs/Data Structures
- `FillH2CCmd8723B()` serializes H2C commands through firmware message boxes.
- Command wrappers include `rtl8723b_set_FwMediaStatusRpt_cmd()`, `rtl8723b_set_FwMacIdConfig_cmd()`, `rtl8723b_set_rssi_cmd()`, `rtl8723b_set_FwPwrMode_cmd()`, `rtl8723b_set_FwPsTuneParam_cmd()`, and `rtl8723b_set_FwPwrModeInIPS_cmd()`.
- Reserved-page helpers construct beacon, PS-Poll, null data, QoS null, and BT QoS null frames.
- `rtl8723b_download_rsvd_page()` and `rtl8723b_download_BTCoex_AP_mode_rsvd_page()` manage beacon-valid polling and firmware page location reporting.
- `rtl8723b_Add_RateATid()` computes RA masks and sends MACID config.

## Control Flow
H2C submission locks `h2c_fwcmd_mutex`, verifies command length and removal state, waits for firmware to clear the selected HME box, writes the extension box for commands longer than three bytes, writes the main box, and advances `LastHMEBoxNum`. Reserved-page download temporarily enables software beacon injection, disables beacon function/TSF updates, clears beacon-valid state, sends a composed management command frame, polls `HW_VAR_BCN_VALID` up to bounded retry counts, restores beacon control and FWHW TXQ state, then sends page-location H2C when linked. Power-mode command construction blends DTIM, Wi-Fi spec, UAPSD, BT coexistence LPS control, and adaptive beacon timing before recording and sending the H2C.

## Dependencies
The file depends on `drv_types.h`, `rtl8723b_hal.h`, `linux/etherdevice.h`, `hal_com_h2c.h`, firmware H2C field macros, register constants (`REG_HMEBOX_*`, `REG_BCN_CTRL`, `REG_FWHW_TXQ_CTRL`, etc.), MLME/security/power-control structures, TX frame allocation, and BT coexistence helpers.

## Integration Points
`hal_intf.c` exposes `FillH2CCmd8723B()` through `rtw_hal_fill_h2c_cmd()`. ODM RSSI and RA paths call `rtl8723b_set_rssi_cmd()` and `rtl8723b_Add_RateATid()`. Join/power-save flows call reserved-page and power-mode commands. BT coexistence uses the AP-mode reserved-page path.

## Risks
H2C command serialization depends on firmware clearing `REG_HMETFR`; failures silently return `_FAIL`. Reserved-page composition uses fixed page size and buffer-size assumptions; overflow goes to error handling, but many offsets depend on correct TX descriptor constants. Beacon-control register state must be restored on all paths to avoid breaking normal beacon transmission. The mutex is interruptible, so callers must handle `_FAIL` on signal interruption.

## Test/Build Signals
Build requires all H2C macros and register constants. Runtime tests should verify H2C success under load, reserved-page download after association, firmware power-save entry/exit, RSSI and MACID config reports, beacon-valid polling completion, and BT coexistence reserved-page placement.
