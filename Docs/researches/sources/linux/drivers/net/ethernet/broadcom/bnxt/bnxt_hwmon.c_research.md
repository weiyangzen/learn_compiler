# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_hwmon.c

## Purpose

`bnxt_hwmon.c` registers a Linux hwmon device for Broadcom `bnxt` adapters that expose firmware temperature monitoring. It queries current temperature and threshold values through HWRM, publishes standard hwmon temperature attributes, adds optional shutdown-threshold sysfs attributes, and notifies userspace when firmware reports thermal threshold events.

## Important APIs/Data Structures

- `bnxt_hwmon_notify_event()` maps firmware thermal event threshold types to hwmon alarm attributes and calls `hwmon_notify_event()`.
- `bnxt_hwrm_temp_query()` sends `HWRM_TEMP_MONITOR_QUERY`; with a `temp` pointer it returns current temperature, otherwise it caches warning/critical/fatal/shutdown thresholds and sets `BNXT_FW_CAP_THRESHOLD_TEMP_SUPPORTED`.
- `bnxt_hwmon_is_visible()` controls standard hwmon attribute visibility based on sensor type and threshold capability.
- `bnxt_hwmon_read()` implements hwmon temperature and alarm reads, converting degrees Celsius to millidegrees.
- `bnxt_hwmon_info`, `bnxt_hwmon_ops`, and `bnxt_hwmon_chip_info` define the hwmon core registration contract.
- `temp1_shutdown_show()` and `temp1_shutdown_alarm_show()` publish optional nonstandard shutdown threshold attributes.
- `bnxt_temp_extra_attrs_visible()` hides shutdown attributes if firmware lacks threshold data or shutdown threshold is zero.
- `bnxt_hwmon_init()` and `bnxt_hwmon_uninit()` manage registration lifecycle.

## Control Flow

Initialization first performs a temperature query with `temp == NULL` so firmware support and threshold values are known before registration. `-EACCES` or `-EOPNOTSUPP` causes unregistration/skip. If already registered, init returns early. Otherwise it calls `hwmon_device_register_with_info()` with the chip info and extra attribute group.

Reads are synchronous HWRM operations for current temperature and alarm status; static thresholds come from cached `bp` fields. Notification is event-driven: firmware async handling updates `bp->thermal_threshold_type`, then `bnxt_hwmon_notify_event()` translates that to the appropriate hwmon alarm notification.

## Dependencies

The file depends on Linux hwmon and hwmon-sysfs APIs, PCI device state, `linux/bnxt/hsi.h` temperature monitor constants, and the local HWRM request API from `bnxt_hwrm.h`. It stores capability and threshold data in `struct bnxt`.

## Integration Points

Driver probe/open flows call `bnxt_hwmon_init()` when `CONFIG_BNXT_HWMON` is enabled, and remove paths call `bnxt_hwmon_uninit()`. Firmware async event paths call `bnxt_hwmon_notify_event()`. HWRM request lifecycle is shared with ethtool and PTP code.

## Risks

Every hwmon read can issue firmware commands, so slow or failing firmware affects sysfs reads. Threshold availability is cached during init; firmware changes after registration may not be reflected unless init runs again. Shutdown threshold attributes are custom extra sysfs files rather than standard hwmon channel attributes. Error paths intentionally collapse some query failures to hidden attributes or `-EIO`.

## Test/Build Signals

Build coverage requires `CONFIG_BNXT_HWMON`. Runtime signals include hwmon device creation, `temp1_input` reads, standard threshold visibility only when firmware reports threshold values, shutdown attribute visibility only with a nonzero shutdown threshold, and userspace notification on warning/critical/fatal/shutdown events.
