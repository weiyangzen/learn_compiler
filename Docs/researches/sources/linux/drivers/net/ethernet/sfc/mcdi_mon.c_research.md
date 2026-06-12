# Research: sources/linux/drivers/net/ethernet/sfc/mcdi_mon.c

## Purpose

`mcdi_mon.c` implements sensor event reporting and optional Linux hwmon integration for MCDI-backed SFC NIC sensors. It maps firmware sensor IDs to readable labels and hwmon classes, logs asynchronous sensor condition events, queries firmware for available sensors, reads sensor values by DMA, and builds dynamic sysfs attributes for values, limits, alarms, and labels.

## Important APIs and Data Structures

- `enum efx_hwmon_type` classifies sensors as temperature, cooling, voltage, current, power, or unknown.
- `efx_hwmon_unit[]` provides log-message units for sensor events.
- `efx_mcdi_sensor_type[]` maps `MC_CMD_SENSOR_*` IDs to labels, hwmon types, and optional port affinity.
- `sensor_status_names[]` maps firmware sensor states to readable strings.
- `efx_mcdi_sensor_event()` is always available and logs MCDI sensor events from event processing.
- Under `CONFIG_SFC_MCDI_MON`, `struct efx_mcdi_mon_attribute` stores each generated hwmon sysfs attribute's device attribute, sensor index/type, hwmon type, limit value, and name.
- `efx_mcdi_mon_probe()` and `efx_mcdi_mon_remove()` create and destroy the hwmon device and backing DMA/attribute allocations.

## Control Flow

Sensor events decode monitor ID, state, and value from the MCDI event qword, look up the best known label/type/unit, and log the reported condition. The hwmon probe path pages through `MC_CMD_SENSOR_INFO` to count sensors, allocates a DMA buffer sized for one value entry per sensor, initializes the update lock, performs an initial `MC_CMD_READ_SENSORS`, allocates enough dynamic attributes for each sensor, then loops through sensor info pages again to build sysfs attributes.

For each present sensor, probe skips sensors tied to a different port, maps the sensor type to an hwmon prefix/index (`temp`, `fan`, `in`, `curr`, or `power`), reads min/max/critical thresholds from the sensor info entry, and adds applicable `_input`, `_min`, `_max`, `_crit`, `_alarm`, and `_label` attributes. Registration uses `hwmon_device_register_with_groups()`.

Attribute reads call `efx_mcdi_mon_get_entry()`, which caches `READ_SENSORS` results for one second under `update_lock`, copies the requested DMA entry, and returns converted values. Temperature values are exported in millidegrees Celsius, power in microwatts, and other values in firmware units already aligned with hwmon expectations.

## Dependencies

This file includes Linux bit operations, slab, hwmon, and stat headers, plus `net_driver.h`, `mcdi.h`, `mcdi_pcol.h`, and `nic.h`. It depends on core MCDI RPC, NIC DMA buffer allocation/free, device driver data linking through the parent device, jiffies-based caching, and firmware commands `MC_CMD_SENSOR_INFO` and `MC_CMD_READ_SENSORS`.

## Integration Points

`efx_mcdi_process_event()` dispatches sensor events into `efx_sensor_event()`/`efx_mcdi_sensor_event()` depending on driver wiring. `mcdi.h` exposes `efx_mcdi_mon_probe()` and `efx_mcdi_mon_remove()` as real functions only when `CONFIG_SFC_MCDI_MON` is enabled, otherwise as no-op inlines. The monitor state lives inside `struct efx_mcdi_data`, and hwmon registration attaches to the PCI device.

## Risks

The static sensor map may lag firmware; unknown sensor IDs are handled but lose labels/types. Sensor state indexing uses paranoid warnings but still dereferences `sensor_status_names[state]`, so unexpected state values are risky if warnings do not prevent use. Dynamic attribute naming relies on 12-byte buffers and hwmon naming conventions. Probe allocates maximum possible attributes but must unwind correctly through `efx_mcdi_mon_remove()` on any failure. Cached DMA readings can be up to one second old, and `NO_READING` returns `-EBUSY` for value reads.

## Test and Build Signals

Build signals include compiling with `CONFIG_SFC_MCDI_MON` enabled and disabled. Runtime signals include sensor-event logs for known and unknown sensors, successful multi-page `SENSOR_INFO` enumeration, hwmon device creation with expected attributes, correct unit conversion for temperature and power, alarm behavior for non-OK states, port-specific sensor filtering, and clean removal after partial probe failure.
