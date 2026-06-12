# Research: sources/linux/drivers/net/wireless/ath/ath12k/thermal.c

## Purpose
This file exposes ath12k radio temperature through hwmon. It sends a WMI temperature query, waits for the asynchronous firmware response, stores the latest Celsius value, and reports it through `temp1_input` in millidegrees Celsius.

## Important APIs and Data Structures
- `ath12k_thermal_temp_show()` is the hwmon sysfs read callback.
- `ath12k_thermal_event_temperature()` records firmware-reported temperature and completes `ar->thermal.wmi_sync`.
- `ath12k_thermal_register()` registers one hwmon device per radio.
- `ath12k_thermal_unregister()` unregisters those devices.
- `SENSOR_DEVICE_ATTR_RO(temp1_input, ...)` defines the visible hwmon attribute.

## Control Flow
A sysfs read guards the wiphy, requires `ATH12K_HW_STATE_ON`, reinitializes the completion, sends `ath12k_wmi_send_pdev_temperature_cmd()`, checks crash flush state, and waits up to `ATH12K_THERMAL_SYNC_TIMEOUT_HZ`. The WMI temperature event path calls `ath12k_thermal_event_temperature()`, which updates `ar->thermal.temperature` under `data_lock` and wakes waiters. Registration loops over `ab->pdevs`; if any hwmon registration fails, previously registered radios are unwound.

## Dependencies
The file depends on Linux hwmon and sysfs helpers, completion synchronization, ath12k WMI temperature command support, `struct ath12k_thermal` from `thermal.h`, `data_lock` for temperature storage, and device state flags from core.

## Integration Points
The register and unregister functions are called from ath12k device setup/teardown. Firmware temperature events are routed into `ath12k_thermal_event_temperature()`. User space consumes the result through the hwmon device attached to the wiphy device.

## Risks
The sysfs read blocks until firmware responds or the timeout expires, so firmware stalls become user-visible latency. The code checks crash flush only after sending the command. Registration depends on both thermal and hwmon configuration: the C file is guarded by thermal declarations, but runtime registration returns early if hwmon is not reachable. A failed mid-loop registration must correctly unwind prior radios.

## Test and Build Signals
Build coverage should include configurations with `CONFIG_THERMAL` and reachable `CONFIG_HWMON`. Runtime signals include presence of `temp1_input`, successful reads while the radio is on, `-ENETDOWN` while off, `-ETIMEDOUT` when firmware does not respond, and cleanup with no stale hwmon devices after driver unload.
