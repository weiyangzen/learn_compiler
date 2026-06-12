# Research: sources/linux/drivers/nvme/host/hwmon.c

## Purpose

`hwmon.c` exposes NVMe controller temperature information through the Linux hwmon subsystem. It reads SMART log temperature fields, reports composite and secondary sensor labels/values, exposes warning/critical thresholds, and writes temperature threshold features when the controller and quirks allow it.

## Important APIs/Data Structures

- `struct nvme_hwmon_data` stores the `struct nvme_ctrl`, a cached `struct nvme_smart_log` buffer, and a mutex serializing SMART log reads.
- `nvme_get_temp_thresh()` and `nvme_set_temp_thresh()` wrap `NVME_FEAT_TEMP_THRESH` get/set feature commands and convert between Kelvin and millidegrees Celsius.
- `nvme_hwmon_get_smart_log()` reads the controller SMART log with `nvme_get_log`.
- `nvme_hwmon_read()`, `nvme_hwmon_write()`, `nvme_hwmon_read_string()`, and `nvme_hwmon_is_visible()` implement the hwmon callback contract.
- `nvme_hwmon_info`, `nvme_hwmon_ops`, and `nvme_hwmon_chip_info` describe one chip channel and nine temperature channels: composite plus eight optional secondary sensors.
- Public lifecycle functions are `nvme_hwmon_init()` and `nvme_hwmon_exit()`.

## Control Flow

- Initialization allocates `nvme_hwmon_data` and a SMART log buffer, reads the SMART log once so visibility decisions know which secondary sensors exist, initializes the mutex, registers the hwmon device with `devm_hwmon_device_register_with_info`, and stores the returned device in `ctrl->hwmon_device`.
- Reads of `temp_max`, `temp_min`, and `temp_crit` avoid a SMART log refresh. Thresholds use feature commands; critical temperature uses `ctrl->cctemp`.
- Reads of `temp_input` and `temp_alarm` take `read_lock`, refresh the SMART log, then return composite temperature, secondary sensor temperature, or the critical-warning temperature bit.
- Writes are allowed only for `temp_max` and `temp_min`; they call the NVMe Set Features temperature threshold command.
- Visibility hides secondary channels with no SMART log sensor value, hides composite critical temperature when `cctemp` is zero, and downgrades threshold files to read-only when `NVME_QUIRK_NO_TEMP_THRESH_CHANGE` is set. Secondary threshold files are hidden when `NVME_QUIRK_NO_SECONDARY_TEMP_THRESH` is set.
- Exit unregisters the hwmon device and frees the SMART log buffer and data object.

## Dependencies

- Shared NVMe controller fields from `nvme.h`: `ctrl->wctemp`, `ctrl->cctemp`, `ctrl->quirks`, `ctrl->device`, and `ctrl->hwmon_device`.
- NVMe helper APIs declared in `nvme.h`: `nvme_get_features`, `nvme_set_features`, and `nvme_get_log`.
- Kernel hwmon API, unit conversion helpers, unaligned little-endian access, mutexes, and devm hwmon registration.
- NVMe UAPI/log constants: `NVME_FEAT_TEMP_THRESH`, threshold bit masks, `NVME_LOG_SMART`, `NVME_NSID_ALL`, `NVME_CSI_NVM`, and `NVME_SMART_CRIT_TEMPERATURE`.

## Integration Points

- NVMe core calls `nvme_hwmon_init()` after controller identification when `CONFIG_NVME_HWMON` is enabled, and `nvme_hwmon_exit()` during controller teardown.
- The hwmon subsystem calls the registered callbacks to expose sysfs attributes for temperature input, max, min, critical, label, and alarm.
- Controller quirk flags from `nvme.h` directly shape which sysfs files appear and whether thresholds are writable.

## Risks

- `is_visible()` relies on the initialization-time SMART log snapshot for secondary sensor presence. If a device reports transient zero sensor values, attributes may be hidden until the hwmon device is recreated.
- NVMe feature commands can return positive NVMe status values, which this file maps to `-EIO`; callers only see a generic Linux error.
- Temperature conversion clamps set thresholds to `NVME_TEMP_THRESH_MASK`, so out-of-range userspace writes are silently bounded at the NVMe field width.
- SMART log reads are serialized, but threshold reads are not tied to SMART log freshness; mixed sysfs reads can reflect different points in time.
- Quirk handling is essential for hardware that cannot change thresholds or secondary thresholds; ignoring it can create sysfs files that fail or misprogram devices.

## Test/Build Signals

- Build signal: functions are compiled only when `CONFIG_NVME_HWMON` enables the declarations in `nvme.h`; otherwise inline no-op stubs are used.
- Registration signal: `nvme_hwmon_init()` returns zero and `ctrl->hwmon_device` is non-NULL after hwmon registration.
- Runtime signal: hwmon sysfs exposes composite temperature and labels, optional secondary sensors only when the SMART log reports them, and writable threshold files only when quirks permit.
- Error signal: failed SMART log or feature commands propagate negative errno or `-EIO` to hwmon reads/writes.
