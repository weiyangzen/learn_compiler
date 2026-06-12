# Research: sources/linux/drivers/acpi/proc.c

## Purpose
Implements the legacy `/proc/acpi/wakeup` interface for enumerating ACPI wake-capable devices and toggling their wakeup-enabled state.

## Important APIs/Data Structures
The file relies on the global `acpi_wakeup_device_list` and `struct acpi_device` wakeup and physical-node fields. Core functions are `acpi_system_wakeup_device_seq_show()`, `acpi_system_write_wakeup_device()`, `physical_device_enable_wakeup()`, and `acpi_sleep_proc_init()`.

## Control Flow
`acpi_sleep_proc_init()` creates the `wakeup` proc entry. Reads open a seq_file and print a table of ACPI wake devices, including associated Linux physical devices when present. Writes accept up to four characters of ACPI bus ID, scan the global wakeup list under `acpi_device_lock`, and toggle wakeup enablement either on the ACPI device itself or on attached physical devices that can wake up.

## Dependencies
Depends on procfs, seq_file, ACPI sleep/core globals, the device wakeup API, and the ACPI device-to-physical-node links maintained elsewhere in the ACPI core.

## Integration Points
This is a user-visible compatibility surface on top of the ACPI wakeup model. It complements, rather than replaces, sysfs wakeup controls for the attached physical devices.

## Risks
The interface is intentionally legacy and only matches a four-character ACPI bus ID prefix. Toggling via procfs can diverge from per-device sysfs expectations if users or tooling mix the two control surfaces.

## Test/Build Signals
The signal is the existence of `/proc/acpi/wakeup` and correct tabular output reflecting `acpi_wakeup_device_list`. Writing a device ID should toggle the reported enabled/disabled state on subsequent reads.
