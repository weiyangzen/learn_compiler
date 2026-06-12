# Research: sources/linux/drivers/acpi/power.c

## Purpose
Implements ACPI power-resource management: discovering power resource objects, reference-counting them, transitioning device-associated resource lists across D-states, and handling wake-resource power sequencing.

## Important APIs/Data Structures
`struct acpi_power_resource` extends `struct acpi_device` with system level, order, refcount, cached state, a lock, and a dependent-device list. `struct acpi_power_resource_entry` links resources into ordered per-device lists. Key APIs include `acpi_extract_power_resources()`, `acpi_add_power_resource()`, `acpi_power_transition()`, `acpi_enable_wakeup_device_power()`, `acpi_disable_wakeup_device_power()`, `acpi_power_get_inferred_state()`, and `acpi_turn_off_unused_power_resources()`.

## Control Flow
Firmware package parsing calls `acpi_extract_power_resources()`, which ensures power-resource devices exist via `acpi_add_power_resource()` and builds ordered lists. Power transitions use `acpi_power_on_list()` then `acpi_power_off_list()` to move from one D-state resource set to another while preserving ordering and rollback on failure. Wake handling powers the wake-resource list, executes `_DSW` or `_PSW`, and later disables both. Global init only installs DMI quirks; later resume and cleanup paths use `acpi_resume_power_resources()` and `acpi_turn_off_unused_power_resources()` to reconcile firmware state with Linux refcounts.

## Dependencies
Depends on ACPI device objects, `_ON`, `_OFF`, `_STA`, `_DSW`, `_PSW`, sysfs link creation, runtime PM (`pm_request_resume()`), DMI quirks, and the global ACPI device lock.

## Integration Points
This file is the shared substrate under ACPI power-manageable devices and wakeup handling across the kernel. It also exposes sysfs groups linking devices to their `power_resources_D*` and `power_resources_wakeup` sets.

## Risks
Correctness depends on firmware accurately modeling shared power resources and on Linux keeping cached state and refcounts synchronized. The code carries platform quirks for broken firmware and can power resources on/off behind drivers' backs to recover consistency, which is necessary but risky.

## Test/Build Signals
Runtime signals include `New power resource`, sysfs `resource_in_use`, wakeup resource links, and debug logs for `Turning ON/OFF` or `_DSW/_PSW` failures. Build-time integration is via many exported ACPI PM helper APIs consumed elsewhere in the ACPI core.
