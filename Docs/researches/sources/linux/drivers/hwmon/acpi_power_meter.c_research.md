# Research: sources/linux/drivers/hwmon/acpi_power_meter.c

## Purpose

This file implements a hwmon driver for ACPI 4.0 power meter devices identified by ACPI ID `ACPI000D`. It exposes platform power measurement, averaging interval, capping limits, trip points, accuracy, battery classification, and descriptive strings through hwmon and extra sysfs attributes. It also handles ACPI notifications for configuration, trip, cap, interval, and active capping events.

## Important APIs and Data Structures

`struct acpi_power_meter_capabilities` mirrors the integer portion of the ACPI `_PMC` package: flags, units, type, accuracy, sampling interval, interval bounds, hysteresis, configurable-cap flag, and cap bounds.

`struct acpi_power_meter_resource` is the per-device state. It stores the ACPI device, lock, hwmon registration, capabilities, model/serial/OEM strings, cached power/cap/average interval, alarm state, cache timing, min/max trip values, optional measured-domain ACPI devices, and the `measures` kobject that holds sysfs links to those domain devices.

The modern hwmon interface is `power_meter_chip_info`, backed by `power_meter_ops` with `.is_visible`, `.read`, and `.write`. Extra legacy-style attributes expose trip points, cap hysteresis, accuracy, battery state, and identifying strings via `power_extra_groups`.

## Control Flow

Probe retrieves the ACPI companion, allocates a resource, initializes its lock and ACPI name/class, optionally waits for ACPI IPMI readiness on Dell systems, reads `_PMC` capabilities, initializes trip values to unknown, reads optional `_PMD` domain devices, registers the hwmon device, and installs an ACPI notify handler.

Reads enter `power_meter_read()` under `resource->lock`. Average power is refreshed by `_PMM` if the cached value is older than the ACPI sampling time. Average interval uses `_GAI`; cap uses `_GHL`; cap alarm either uses notification state or recomputes by comparing power and cap on systems without notification capability. Writes route `power1_cap` to `_SHL` and `power1_average_interval` to `_PAI`, with bounds checked against `_PMC`.

Trip-point sysfs stores set cached min/max values and call `_PTP` only after both trip points are known. The ACPI method wants max then min, so `set_acpi_trip()` swaps the local min/max order before calling firmware.

ACPI notifications are serialized by the global `acpi_notify_lock`. A configuration notification unregisters the current hwmon device, rereads capabilities and domain links, then registers a replacement hwmon device. Other notifications update cached cap or alarm state and call `sysfs_notify()`, then emit an ACPI netlink event.

## Dependencies

This driver depends on ACPI evaluation APIs (`acpi_evaluate_integer()`, `acpi_evaluate_object()`, `acpi_extract_package()`), ACPI platform-device binding, hwmon channel APIs, sysfs/kobject helpers, DMI, mutexes, jiffies, and optional `CONFIG_ACPI_IPMI`. It uses `hwmon_device_register_with_info()` rather than generated `SENSOR_DEVICE_ATTR` for the main power channel.

## Integration Points

The driver binds to ACPI devices via `power_meter_ids`. Its hwmon integration exposes a `power` channel whose visible attributes depend on `_PMC` flags and the global hardware-capping policy (`cap_in_hardware` or `force_cap_on`). Optional `_PMD` packages are represented as symlinks under the ACPI device's `measures` directory. ACPI notifications update both sysfs watchers and ACPI netlink listeners.

## Risks

Firmware behavior is the primary risk. Invalid `_PMC` packages, unsupported units, malformed `_PMD` references, or methods returning failure codes make probe or individual attributes fail. Power capping is intentionally hidden unless hardware capping is considered safe; `force_cap_on` can override that and may expose unsafe software caps. Configuration notifications unregister and reregister hwmon devices at runtime, which can surprise userspace holding old sysfs paths.

There is also a duplicated unreachable `return sysfs_emit(...)` line in `power1_accuracy_show()`. It is harmless at runtime but is a code-quality signal that compiler warnings or static analysis may flag.

## Test and Build Signals

Build coverage needs ACPI, platform, hwmon, and sysfs support. Runtime signals are successful binding to `ACPI000D`, valid `_PMC` parsing, hwmon attributes visible according to capability flags, correct milliwatt scaling for power/cap/trip values, proper bounds rejection for cap and interval writes, correct creation/removal of `measures` links, and notification tests that trigger `sysfs_notify()` without leaking strings, domain references, or stale hwmon devices.
