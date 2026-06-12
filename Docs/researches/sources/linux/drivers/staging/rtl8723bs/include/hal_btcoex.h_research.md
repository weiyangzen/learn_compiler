# Research: sources/linux/drivers/staging/rtl8723bs/include/hal_btcoex.h

## Purpose
This header declares the WiFi/Bluetooth coexistence interface used by the RTL8723BS HAL. It stores minimal coexistence state in `hal_com_data` and exposes notification/control hooks for power, scan, connect, media status, special packets, IQK, BT info, suspend, halt, LPS, AMPDU, and RA mask coordination.

## Important APIs and Data Structures
`struct bt_coexist` stores `bBtExist`, `btTotalAntNum`, `btChipType`, and `bInitlized`. Public APIs include setters/query helpers such as `hal_btcoex_SetBTCoexist()`, `hal_btcoex_IsBtExist()`, `hal_btcoex_IsBtDisabled()`, `hal_btcoex_SetPgAntNum()`, `hal_btcoex_SetSingleAntPath()`, lifecycle hooks `hal_btcoex_Initialize()`, `hal_btcoex_PowerOnSetting()`, `hal_btcoex_InitHwConfig()`, notification hooks, `hal_btcoex_Handler()`, and policy queries such as `hal_btcoex_IsBTCoexCtrlAMPDUSize()`, `hal_btcoex_IsBtControlLps()`, `hal_btcoex_RpwmVal()`, `hal_btcoex_LpsVal()`, `hal_btcoex_GetRaMask()`, and `hal_btcoex_RecordPwrMode()`.

## Control Flow
The header has no implementation. In the listed HAL files, coexistence flow begins with power-on setting, efuse parsing of BT presence/antenna/path, storage into coexistence state, hardware config after init, scan/connect/IQK notifications around MLME and calibration, BT-info C2H notifications, and RA-mask filtering during rate adaptation.

## Dependencies
The header includes `drv_types.h`, making it dependent on `struct adapter` and the central driver type stack. It is included by `hal_data.h`, which embeds `struct bt_coexist`.

## Integration Points
`rtl8723b_hal_init.c` calls coexistence setters during efuse parsing, applies `hal_btcoex_GetRaMask()` in `UpdateHalRAMask8723B()`, notifies scan/connect events from `SetHwReg8723B()`, and forwards BT-info C2H events. `sdio_halinit.c` calls power-on and init hardware config, wraps IQK notifications, and configures antenna/path choices from efuse data.

## Risks
Coexistence decisions can directly reduce rate masks, alter LPS behavior, and coordinate calibration timing. Incorrect BT existence or antenna-path parsing can harm both WiFi and BT performance. Several APIs take raw `u8` states or packet types, so caller/implementation enum agreement is required.

## Test and Build Signals
Build signals include prototypes matching the coexistence implementation. Runtime signals include efuse-derived BT coexistence state, BT-info C2H packets reaching `hal_btcoex_BtInfoNotify()`, RA masks filtered when BT requires it, IQK notifications bracketing calibration, and stable scan/connect/LPS behavior with BT enabled and disabled.
