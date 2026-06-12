# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192se/dm.c

## Purpose
This file implements RTL8192SE dynamic management. It periodically adjusts EDCA parameters, TX power tracking, rate-adaptive masks, baseband MRC, initial gain/DIG behavior, false-alarm backoff, and dynamic TX power based on link state, RSSI/PWDB, traffic direction, firmware version, and RF type.

## Important APIs and Data Structures
- `rtl92s_dm_init()` initializes driver-controlled DM, undecorated smoothed PWDB, dynamic TX power, EDCA turbo, rate-adaptive mask state, thermal tracking, DIG tables, and firmware CCA checking.
- `rtl92s_dm_watchdog()` is the periodic entry point and runs all DM checks.
- `rtl92s_dm_init_edca_turbo()` resets EDCA turbo state.
- Static EDCA tables select BE EDCA values by peer vendor and direction.
- `rtlpriv->dm`, `rtlpriv->dm_digtable`, `rtlpriv->ra`, and `rtlpriv->falsealm_cnt` carry runtime state.

## Control Flow
Initialization sets driver DM defaults and enables the required firmware-side support. The watchdog first adjusts EDCA based on unicast TX/RX byte deltas and non-BE traffic, then alternates thermal-meter trigger/readback for TX power tracking, updates initial gain from false alarm/RSSI state, adjusts dynamic TX power near strong signals, refreshes rate tables when RSSI state changes, and toggles MRC based on path RSSI.

## Dependencies
The file depends on `def.h` for firmware command IDs and thresholds, `phy.h` for RF register access and TX power updates, `fw.h` for firmware version access, and `reg.h` for BB/MAC register constants. It also calls rtlwifi core helpers for station lookup, register IO, and HAL operation dispatch.

## Integration Points
`sw.c` registers `rtl92s_dm_watchdog` through the 8192SE HAL ops in the complete driver. `hw.c` invokes `rtl92s_dm_init()` after hardware initialization and calls `rtl92s_dm_init_edca_turbo()` from QoS/AC setup. `phy.c` receives firmware commands and TX power updates requested here.

## Risks
Several paths are firmware-version dependent, and incorrect version handling can select the wrong command mechanism. `useramask` is calculated and then forced false in init, making the RA mask path effectively disabled unless changed elsewhere. Static counters in EDCA logic are shared across calls and assume one device context. Dynamic TX power and DIG are skipped for 2T2R, so behavior differs by RF type.

## Test and Build Signals
Build signals include all DM enum and field references resolving. Runtime signals include watchdog execution without register timeouts, EDCA changes under traffic, thermal tracking firmware commands, stable RSSI-dependent rate changes, MRC toggling on 1T2R, and TX power updates when near-field thresholds are crossed.
