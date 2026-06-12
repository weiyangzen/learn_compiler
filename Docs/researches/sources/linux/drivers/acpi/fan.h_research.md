# Research: sources/linux/drivers/acpi/fan.h

## Purpose
This header defines the shared ACPI fan driver contract. It centralizes supported ACPI IDs, the driver-private data structures for ACPI 4 fan control, and helper prototypes consumed by the fan implementation split across multiple source files.

## Important APIs/Data Structures
- `ACPI_FAN_DEVICE_IDS` is the shared device-ID list used by both the fan driver and ACPI power-management code.
- `struct acpi_fan_fps` represents one fan performance state from `_FPS`, including control value, trip point, speed, noise, power, and the backing sysfs attribute.
- `struct acpi_fan_fif` models `_FIF` capability metadata.
- `struct acpi_fan_fst` models `_FST` runtime state data.
- `struct acpi_fan` is the per-device private state: ACPI handle, ACPI4 capability flags, `_FIF`/`_FPS` state, optional hwmon device, thermal cooling device, and dynamic sysfs attributes.
- Inline validators `acpi_fan_speed_valid()` and `acpi_fan_power_valid()` sanitize firmware placeholder values.

## Control Flow
- This file does not implement runtime flow, but its types shape the rest of the fan stack:
  `fan_core.c` fills `struct acpi_fan`, `fan_attr.c` consumes `struct acpi_fan_fps` and per-device attributes, and `fan_hwmon.c` uses the same state to expose measurements.

## Dependencies
- Generic kernel type headers, `limits.h`, and `kconfig.h`.
- `CONFIG_HWMON` visibility affects whether hwmon helpers are real functions or inline stubs.

## Integration Points
- Device-ID sharing means additions here affect fan driver matching and any other ACPI code that references the same list.
- The function declarations define the internal split between core control logic, sysfs attributes, and hwmon registration.

## Risks
- The shared device-ID macro is order-sensitive: comments explicitly require adding new IDs before the generic `PNP0C0B` entry.
- The `struct acpi_fan` layout couples multiple compilation units; mismatched assumptions about initialization order or validity of `has_fst` / `acpi4` would break the stack.

## Test/Build Signals
- Successful compilation of the fan-related source files against this header is the primary build signal.
- `CONFIG_HWMON` changes whether hwmon integration is linked in or compiled away via stubs.
