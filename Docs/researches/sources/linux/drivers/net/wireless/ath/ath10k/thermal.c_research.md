# Research: sources/linux/drivers/net/wireless/ath/ath10k/thermal.c

## Purpose
Connects ath10k firmware thermal support to Linux thermal cooling and hwmon interfaces. It exposes throttle state control and optional temperature reads through WMI quiet mode and temperature commands.

## Important APIs/Data Structures
Public functions are `ath10k_thermal_register()`, `ath10k_thermal_unregister()`, `ath10k_thermal_event_temperature()`, and `ath10k_thermal_set_throttling()`. It defines `ath10k_thermal_ops` for thermal cooling devices and a `temp1_input` hwmon sensor attribute.

## Control Flow
Register exits early unless firmware advertises `WMI_SERVICE_THERM_THROT`, then registers a cooling device, creates a sysfs symlink, initializes quiet period, and optionally registers hwmon when firmware supports temperature reads. Setting throttle stores a percentage and calls quiet-mode WMI with duration derived from period times throttle percentage. Temperature reads send WMI get-temperature, wait for completion, and return millidegrees Celsius from the last WMI event.

## Dependencies
Depends on Linux thermal, hwmon, sysfs, ath10k WMI ops, `conf_mutex`, `data_lock`, completions, and firmware service-map bits.

## Integration Points
WMI temperature events call `ath10k_thermal_event_temperature`. Thermal framework calls cooling ops. Userspace can read hwmon temp and inspect the cooling-device symlink under the ath10k device.

## Risks
Temperature read blocks under `conf_mutex` and can time out if firmware does not respond. Throttling silently no-ops when service or WMI op is absent. Quiet-mode parameters are percentage-derived, so bounds checking is critical. The warning string has a typo but behavior is unaffected.

## Test/Build Signals
Build needs reachable `CONFIG_THERMAL` for real functions and optional `CONFIG_HWMON` for sensor registration. Runtime signals include a cooling device, `cooling_device` symlink, optional `ath10k_hwmon/temp1_input`, successful WMI quiet-mode commands, and timeout/error logs when firmware fails to answer.
