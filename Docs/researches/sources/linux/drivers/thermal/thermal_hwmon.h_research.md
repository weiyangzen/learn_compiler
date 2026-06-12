# Research: sources/linux/drivers/thermal/thermal_hwmon.h

## Purpose
This header declares the optional hwmon bridge for thermal zones and provides no-op stubs when thermal hwmon support is disabled.

## Important APIs/Data Structures
The APIs are `thermal_add_hwmon_sysfs()`, `devm_thermal_add_hwmon_sysfs()`, and `thermal_remove_hwmon_sysfs()`. They all take `struct thermal_zone_device *`, and the devm form also takes the owning `struct device *`.

## Control Flow
When `CONFIG_THERMAL_HWMON` is enabled, callers link to the implementation in `thermal_hwmon.c`. Otherwise, add helpers return `0` and remove is empty, allowing callers to keep a single code path.

## Dependencies
The header depends on `linux/thermal.h` for `struct thermal_zone_device` and on Kconfig selection for `CONFIG_THERMAL_HWMON`.

## Integration Points
Thermal zone registration code and platform drivers use this header to expose thermal zones under hwmon without directly depending on hwmon implementation details.

## Risks
Disabled stubs return success, so callers cannot distinguish "hwmon not configured" from "hwmon registered". Any behavior that requires hwmon visibility must check configuration outside this API.

## Test/Build Signals
Build both with and without `CONFIG_THERMAL_HWMON`. Runtime signal with the option enabled is creation of hwmon temperature files; with it disabled, thermal zones should still register successfully without hwmon files.
