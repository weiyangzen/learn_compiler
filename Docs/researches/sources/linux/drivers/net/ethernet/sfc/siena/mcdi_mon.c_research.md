# Research: sources/linux/drivers/net/ethernet/sfc/siena/mcdi_mon.c

## Purpose

This file implements MCDI sensor event reporting and, when `CONFIG_SFC_SIENA_MCDI_MON` is enabled, Linux hwmon registration for Siena firmware sensors. It maps MC sensor identifiers to hwmon classes, reads sensor values through `MC_CMD_READ_SENSORS`, exposes sysfs attributes, and unregisters/free resources during removal.

## Important APIs/Data Structures

- `enum efx_hwmon_type` classifies firmware sensors as temperature, cooling/fan-like, voltage, current, power, or unknown.
- `efx_hwmon_unit[]` supplies units for event log messages, while `sensor_status_names[]` maps firmware sensor states to readable status text.
- `efx_mcdi_sensor_type[]` maps `MC_CMD_SENSOR_*` identifiers to labels, hwmon classes, and optional port ownership. This table drives both event messages and sysfs attribute naming/filtering.
- `efx_siena_mcdi_sensor_event()` decodes asynchronous sensor events and logs the sensor type, label, firmware state, value, and unit.
- `struct efx_mcdi_mon_attribute` wraps a `device_attribute` with sensor index, firmware sensor type, hwmon class, cached limit value, and stable sysfs attribute name.
- `efx_siena_mcdi_mon_probe()` discovers available sensors, allocates the DMA value buffer and sysfs attributes, filters port-specific sensors, and registers the hwmon device.
- `efx_siena_mcdi_mon_remove()` unregisters the hwmon device and frees attributes, attribute groups, and the DMA buffer.

## Control Flow

- Sensor events are handled immediately from an MCDI event: the event fields provide monitor type, state, and value; the code looks up a known label and hwmon type when possible, falls back for unknown sensors, and emits a `netif_err()` hardware log.
- Hwmon probe first walks `MC_CMD_SENSOR_INFO` pages, counting set sensor bits while following the page-next flag. If no sensors are reported, probe exits successfully without creating a hwmon device.
- Probe then allocates one DMA entry per sensor, initializes `update_lock`, performs an initial `READ_SENSORS`, allocates an attribute object array and an attribute pointer group sized for up to six attributes per sensor.
- The second probe pass revisits sensor-info pages, skips absent sensors and sensors assigned to another port, assigns hwmon prefixes and indices (`temp`, `fan`, `in`, `curr`, `power`), extracts min/max/critical limits, and adds input, limit, alarm, and label attributes as appropriate.
- Sysfs reads call `efx_mcdi_mon_get_entry()`, which reuses cached DMA sensor data for one second or refreshes it with `efx_mcdi_mon_update()` under a mutex. Value reads convert temperatures to millidegrees Celsius and power to microwatts to match hwmon conventions.
- Remove unregisters the hwmon device if it exists, frees the allocated attribute arrays, and releases the DMA buffer.

## Dependencies

- Includes kernel `bitops`, `slab`, `hwmon`, and `stat` support for bit counting, allocation, hwmon registration, and sysfs permissions.
- Depends on `net_driver.h`, `mcdi.h`, `mcdi_pcol.h`, and `nic.h` for NIC state, MCDI buffer macros, firmware sensor constants, DMA buffer allocation, port numbering, and MCDI RPCs.
- Uses `efx_siena_mcdi_rpc()` to issue `MC_CMD_SENSOR_INFO` and `MC_CMD_READ_SENSORS`.
- Uses `efx_siena_alloc_buffer()` and `efx_siena_free_buffer()` for the firmware-written DMA sensor value buffer.
- Hwmon support is compiled only under `CONFIG_SFC_SIENA_MCDI_MON`; `efx_siena_mcdi_sensor_event()` is always present because sensor events can still be logged without sysfs monitoring.

## Integration Points

- `efx_siena_mcdi_process_event()` dispatches `MCDI_EVENT_CODE_SENSOREVT` through the driver's sensor-event hook to `efx_siena_mcdi_sensor_event()`.
- Driver probe code can call `efx_siena_mcdi_mon_probe()` after MCDI is available to create the hwmon device under the PCI device, and teardown calls `efx_siena_mcdi_mon_remove()`.
- Sysfs consumers read standard hwmon attributes generated from firmware sensor types, such as `temp*_input`, `temp*_max`, `fan*_alarm`, `in*_label`, `curr*_input`, and `power*_input`.
- Firmware controls the sensor list, limits, status, and DMA value entries; this file translates those into kernel-facing hwmon naming, units, and alarms.

## Risks

- `efx_siena_mcdi_sensor_event()` warns for unknown state indexes but still indexes `sensor_status_names[state]`; unexpected firmware state values could produce a bad pointer rather than a clean fallback.
- Sensor table coverage may lag firmware. Unknown sensor types are handled as generic `in*` hwmon entries or unnamed event sensors, which can be ambiguous to users.
- Probe relies on correct sensor count and page masks from firmware to size the DMA buffer and attributes. Inconsistent firmware metadata could make later DMA entry indexes invalid.
- Sysfs value reads copy the requested DMA entry even if `efx_mcdi_mon_update()` fails; the function returns the error, but stale data has already been read internally.
- The one-second cache reduces MCDI traffic but means hwmon reads are not always live, and concurrent sysfs reads serialize through `update_lock`.
- Cooling sensors are exposed as `fan*` even when the label says heatsink, because hwmon lacks a better class; consumers should use labels for interpretation.

## Test/Build Signals

- Build signals should cover `CONFIG_SFC_SIENA_MCDI_MON=y` for real hwmon registration and the disabled configuration through the inline stubs declared in `mcdi.h`.
- Probe validation should include firmware that reports zero sensors, one sensor page, and multiple pages using the page-next bit.
- Runtime hwmon checks should verify sysfs attribute creation, one-second caching behavior, value conversion for temperature and power, alarm reporting for non-OK states, and label output.
- Event-path checks should inject or observe sensor events for known and unknown sensor types and for warning/fatal/no-reading states.
- Removal tests should confirm the hwmon device unregisters cleanly and DMA/attribute allocations are freed after partial probe failures as well as normal teardown.
