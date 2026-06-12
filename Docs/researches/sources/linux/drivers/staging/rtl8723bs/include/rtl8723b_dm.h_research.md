# Research: sources/linux/drivers/staging/rtl8723bs/include/rtl8723b_dm.h

## Purpose
Declares RTL8723B dynamic-mechanism initialization and watchdog hooks for link adaptation and PHY/RF tuning.

## Important APIs/Data Structures
Functions are `rtl8723b_init_dm_priv`, `rtl8723b_InitHalDm`, `rtl8723b_HalDmWatchDog`, `rtl8723b_HalDmWatchDog_in_LPS`, and `rtl8723b_hal_dm_in_lps`.

## Control Flow
After HAL initialization, dynamic-management private state is initialized. Periodic watchdog callbacks run during active operation, while LPS-specific variants run when the device is in low-power state and only a constrained subset of dynamic work is appropriate.

## Dependencies
Depends on `struct adapter` and on HAL/ODM state defined outside this header. Dynamic feature flags are declared in `rtw_mlme_ext.h`.

## Integration Points
Called through generic HAL dynamic-management wrappers in `hal_intf.h` and scheduled by MLME/power-control periodic work. It influences rate adaptation, DIG, antenna diversity, and RF calibration through lower HAL layers.

## Risks
Watchdog code touches hardware while link and power state may be changing. LPS variants must avoid waking or reconfiguring hardware unexpectedly. Missing initialization can leave ODM state inconsistent.

## Test/Build Signals
Runtime signals include stable throughput/RSSI behavior, no watchdog crashes during suspend/LPS, and expected periodic DM activity after association.
