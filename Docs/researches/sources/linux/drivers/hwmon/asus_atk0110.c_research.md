# Research: sources/linux/drivers/hwmon/asus_atk0110.c

## Purpose
This driver exposes ASUS ATK0110 ACPI hardware monitor sensors through legacy sysfs hwmon attributes. It supports both the older RTMP/RVLT/RFAN ACPI methods and the newer GGRP/GITM/SITM demultiplexed interface, then creates voltage, temperature, and fan attributes based on ACPI enumeration packages.

## Important APIs and Data Structures
`struct atk_data` owns the ACPI handles, old/new interface mode, EC enable state, dynamic sensor list, hwmon attribute groups, and debugfs state. `struct atk_sensor_data` stores one sensor's id, type, limits, cached value, ACPI label, and generated `device_attribute` names. `struct atk_acpi_input_buf` and `struct atk_acpi_ret_buffer` describe the binary buffers passed to GITM/SITM.

Important functions include `atk_probe_if()`, `atk_enumerate_old_hwmon()`, `atk_enumerate_new_hwmon()`, `atk_add_sensor()`, `atk_read_value_old()`, `atk_read_value_new()`, and the sysfs show callbacks. ACPI entry points are `acpi_evaluate_object_typed()`, `acpi_evaluate_integer()`, and `acpi_get_handle()`.

## Control Flow
`atk0110_init()` first requires ACPI resource enforcement, applies DMI overrides that force the new interface, and registers the platform driver. Probe resolves the ATK0110 ACPI handle, optionally reads board id data, detects old versus new methods, enumerates sensors, builds one attribute group containing input/label/two limit attributes for each enabled sensor, registers the `atk0110` hwmon device, and initializes debugfs.

For reads, generated attributes map back to `struct atk_sensor_data`. The driver uses a one-second cache; old-interface reads call the type-specific RTMP/RVLT/RFAN method, while new-interface reads call GITM with the sensor id and validate the returned buffer flag. Temperature values and limits are converted from deci-Celsius to hwmon milli-Celsius.

## Dependencies
This file depends on ACPI, DMI, platform driver binding for HID `ATK0110`, hwmon sysfs helpers, debugfs when enabled, and `acpi_resources_are_enforced()` safety policy. The new interface may also require EC enable/disable through management class ids.

## Integration Points
The driver registers classic hwmon sysfs attributes via `hwmon_device_register_with_groups()` rather than modern `hwmon_ops`. It exposes debugfs helpers for raw GGRP/GITM inspection. It coordinates with ACPI firmware by enabling the ATK EC for new-interface enumeration and disabling it again on removal if the driver enabled it.

## Risks
ACPI package validation is defensive, but broken firmware packages can still suppress sensors or return invalid values. The heuristic prefers the old interface when both are present unless `new_if` or DMI override is used, because some boards advertise unusable new methods. EC enable/disable failures can leave firmware state changed.

The local snapshot shows duplicated assignment in `atk_probe_if()` and the excerpt around `atk_input_show()` must be checked carefully in a build, but the intended control flow is clear.

## Test/Build Signals
Important build signals are ACPI, DMI, debugfs stubs, and dynamic attribute creation. Runtime tests should confirm init refuses unsafe ACPI resource settings, both old and new method paths enumerate sensors, temperature scaling is correct, one-second caching works, and remove unregisters hwmon/debugfs and restores EC state.
