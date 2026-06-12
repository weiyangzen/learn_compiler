# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192se/dm.h

## Purpose
This header declares RTL8192SE dynamic-management enums, thresholds, feature-disable flags, TX high-power levels, and the exported DM entry points used by hardware and watchdog code.

## Important APIs and Data Structures
- `enum dm_dig_alg`, `enum dm_dig_two_port_alg`, `enum dm_dig_dbg`, and `enum dm_dig_sta` classify DIG algorithms and state.
- `enum dm_ratr_sta` defines RSSI/rate-adaptive levels from high through ultralow.
- `DM_TYPE_BYFW` and `DM_TYPE_BYDRIVER` select firmware- or driver-owned DM behavior.
- `HAL_DM_DIG_DISABLE` and `HAL_DM_HIPWR_DISABLE` mask DIG and high-power features.
- Threshold constants define near-field TX power and high-power DIG boundaries.
- Exports: `rtl92s_dm_watchdog()`, `rtl92s_dm_init()`, and `rtl92s_dm_init_edca_turbo()`.

## Control Flow
The header has no runtime control flow. Its constants steer branches inside `dm.c` and related PHY/HW code.

## Dependencies
The header uses `BIT()` and common integer types supplied by includers. It is included by `dm.c`, `hw.c`, and `phy.c`.

## Integration Points
`hw.c` initializes DM after hardware bring-up and resets EDCA turbo during QoS changes. The watchdog callback exposed through the driver HAL uses the prototypes here. Firmware command handling in `phy.c` checks DM flags and DIG table state defined by this interface.

## Risks
The enum values are used as persistent state and firmware-adjacent policy. Changing them can alter rate adaptation and DIG behavior. Threshold tuning directly affects transmit power and receiver gain behavior under strong-signal conditions.

## Test and Build Signals
Build validation comes from successful inclusion by DM/HW/PHY files. Runtime validation includes watchdog stability, expected rate-adaptive state transitions, correct EDCA reset behavior, and no unintended disabling of DIG or high-power features.
