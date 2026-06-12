# Research: sources/linux/drivers/net/wireless/ath/ath12k/thermal.h

## Purpose
This header defines ath12k thermal state and exposes registration/event APIs, with stubs when thermal framework support is unavailable.

## Important APIs and Data Structures
- `struct ath12k_thermal` stores the WMI completion, last Celsius temperature, and hwmon device pointer.
- `ATH12K_THERMAL_SYNC_TIMEOUT_HZ` sets a five-second temperature query timeout.
- `ath12k_thermal_register()`, `ath12k_thermal_unregister()`, and `ath12k_thermal_event_temperature()` are the public thermal hooks.

## Control Flow
The header has no runtime control flow. Preprocessor flow uses `IS_REACHABLE(CONFIG_THERMAL)` to select real prototypes or inline no-op implementations.

## Dependencies
The structure uses `struct completion` and `struct device`, supplied by kernel headers included in translation units using this header. The APIs rely on ath12k core types such as `struct ath12k_base` and `struct ath12k`.

## Integration Points
`struct ath12k` embeds `struct ath12k_thermal`, while core initialization and WMI temperature event paths call the declared functions. The stubs let call sites remain unconditional across thermal-enabled and thermal-disabled builds.

## Risks
The comments state temperature is protected by `data_lock`, so all writers and readers must follow that convention. The build gate is based on `CONFIG_THERMAL`, while `thermal.c` also checks `CONFIG_HWMON` reachability during registration; callers must not assume a successful thermal registration means a hwmon device exists.

## Test and Build Signals
Compile with `CONFIG_THERMAL` enabled and disabled. With thermal disabled, call sites should link against stubs. With thermal enabled, `ath12k_thermal` initialization must provide a valid completion before any sysfs read path can wait on it.
