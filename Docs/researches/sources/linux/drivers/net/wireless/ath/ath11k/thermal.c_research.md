# Research: sources/linux/drivers/net/wireless/ath/ath11k/thermal.c

## Purpose

`thermal.c` integrates ath11k radios with Linux thermal cooling and hwmon. It exposes a cooling-device throttle state, sends firmware thermal mitigation commands, reads firmware-reported temperature, and publishes temperature through hwmon when available.

## Important APIs/Data Structures

- `ath11k_thermal_ops` implements thermal cooling callbacks for maximum, current, and set throttle state.
- `ath11k_thermal_set_throttling()` converts a throttle state into `struct thermal_mitigation_params` and sends it to firmware.
- `ath11k_thermal_register()` and `ath11k_thermal_unregister()` create and remove thermal cooling devices, sysfs links, and optional hwmon devices.
- `ath11k_thermal_show_temp()` handles `temp1_input` reads by issuing a WMI pdev temperature command and waiting for completion.
- `ath11k_thermal_event_temperature()` is the WMI event-side completion path that stores the Celsius temperature and completes the pending read.

## Control Flow

Registration skips work once the device is already registered, then iterates radios. Each radio receives a thermal cooling device named `ath11k_thermal`, a `cooling_device` sysfs link under the wiphy device, and optionally an `ath11k_hwmon` device with `temp1_input`.

Cooling state reads lock `conf_mutex` and return the stored throttle state. State writes validate the requested state against `ATH11K_THERMAL_THROTTLE_MAX`, lock `conf_mutex`, send firmware mitigation if the radio is on, and update cached state only on success.

Temperature reads require `ATH11K_STATE_ON`, reinitialize the completion, send the pdev temperature WMI command, check crash-flush state, wait for `ATH11K_THERMAL_SYNC_TIMEOUT_HZ`, copy the latest temperature under `data_lock`, and return millidegrees Celsius. Firmware temperature events update `ar->thermal.temperature` under `data_lock` and complete the wait.

## Dependencies

The file depends on Linux device, sysfs, thermal, and hwmon APIs, plus `core.h` and `debug.h`. Firmware integration uses `ath11k_wmi_send_pdev_temperature_cmd()` and `ath11k_wmi_send_thermal_mitigation_param_cmd()`. Synchronization depends on `conf_mutex`, `data_lock`, and `struct completion` state in `ath11k_thermal`.

## Integration Points

The thermal framework calls cooling-device operations to control throttling. hwmon/sysfs calls `ath11k_thermal_show_temp()` for temperature reads. WMI event handling calls `ath11k_thermal_event_temperature()` to satisfy pending reads. Firmware mitigation commands are tied to per-pdev IDs and only sent when the radio is on.

## Risks

`ath11k_thermal_register()` returns early if hwmon is not reachable inside the per-radio loop, which means later radios are not processed in that configuration. Temperature reads are synchronous and can time out if firmware does not respond or crash flush begins after the command. Throttle state is cached only after successful firmware command transmission, so state and firmware can diverge if firmware accepts a command but later fails internally.

## Test/Build Signals

Build signals include configurations with reachable thermal support and with/without HWMON. Runtime signals include visible cooling-device registration, a `cooling_device` symlink under each wiphy, valid `temp1_input` output in millidegrees, successful throttle state changes, and firmware WMI command success. Failure tests should cover off-state temperature reads, timeout behavior, and invalid throttle values over 100.
