# Research: sources/linux/drivers/staging/rtl8723bs/hal/hal_btcoex.c

## Purpose
Provides the driver-facing Bluetooth coexistence wrapper for RTL8723BS. It owns the global coexistence context, binds it to an adapter, implements callback functions for chip-specific policy code, dispatches Wi-Fi/BT notifications to one- or two-antenna policy modules, and exposes helper APIs used by the rest of the HAL.

## Important APIs and Data Structures
`GLBtCoexist` is the global `struct btc_coexist` context. `hal_btcoex_Initialize` clears and binds it, sets SDIO interface type, and installs all function pointers. Static callbacks implement availability checks, LPS/low-power control, aggregation control, Wi-Fi status queries, typed `BTC_GET_*` and `BTC_SET_*` handlers, register I/O, BB/RF access, BT register write H2C, and H2C fill. Public driver APIs include `hal_btcoex_SetBTCoexist`, `hal_btcoex_SetPgAntNum`, `hal_btcoex_PowerOnSetting`, `hal_btcoex_InitHwConfig`, notify wrappers, `hal_btcoex_Handler`, LPS/RPWM queries, RA mask query, and power-mode recording.

## Control Flow
Initialization zeroes the global context, binds the adapter, assigns callbacks, and resets scan/IQK flags. Public notify APIs call `EXhalbtcoutsrc_*`, which checks availability, updates counters, honors manual control for most runtime notifications, maps driver states into `BTC_*` enums, and dispatches to `EXhalbtc8723b1ant_*` or `EXhalbtc8723b2ant_*` based on `boardInfo.btdmAntNum`. The `BTC_GET_*` callback translates driver state into coexistence data such as Wi-Fi connected/busy/scan/link, RSSI, bandwidth, traffic direction, firmware version, channel, AP count, and LPS mode. The `BTC_SET_*` callback mutates `btInfo` flags or triggers actions like aggregation reset, LPS enter/leave, low-power disable, and RA mask update.

## Dependencies
The file includes `hal_data.h`, `hal_btcoex.h`, and `Mp_Precomp.h`. It depends on adapter MLME/security/power structures, `GET_HAL_DATA`, `rtw_btcoex_*` helpers, register I/O helpers, BB/RF PHY helpers, H2C command fill, station lookup and RA mask update helpers, kernel timing utilities, and one-/two-antenna coexistence modules.

## Integration Points
This is the central bridge between the main Wi-Fi driver and chip-specific BT coexistence policies. Other driver code calls `hal_btcoex_*` on power, scan, connect, media, packet, IQK, suspend, halt, and periodic events. Policy modules call back into this wrapper through `struct btc_coexist` to read/write registers, query Wi-Fi state, issue H2C commands, and request driver behavior changes.

## Risks
The global singleton context limits multi-adapter safety. `EXhalbtcoutsrc_LpsNotify` contains a duplicated `return` after the availability check, making the rest of that function unreachable in the shown code. Several callback actions are stubbed or return false, including BT register reads, GET_BT_RSSI, MIMO PS, BT info/coex control, and 8723B antenna control. `halbtcoutsrc_SetBtReg` ignores `RegType` and only sends low-byte value/address H2C operations with a fixed delay. Type-erased get/set buffers can be misused by callers. Scan and IQK state are global flags.

## Test and Build Signals
Build signals are resolved one- and two-antenna policy symbols plus all driver helper APIs. Runtime signals include successful `hal_btcoex_Initialize`, correct antenna-count dispatch, increasing statistics counters for notifications, BT-info notifications suppressed during IQK, aggregation/LPS side effects visible in driver state, and coexistence policy still receiving periodic calls through `hal_btcoex_Handler`.
