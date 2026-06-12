# Research: sources/linux/drivers/platform/surface/surface_gpe.c

## Purpose
This driver enables lid wake from suspend on selected Intel-based Microsoft Surface devices by configuring the ACPI GPE associated with the lid.

## Important APIs/data structures
The device database is `dmi_lid_device_table`, which maps Surface model DMI matches to a software-node property containing a `gpe` number. `struct surface_lid_device` stores that GPE number after probe. The central helper is `surface_lid_enable_wakeup()`, which calls `acpi_set_gpe_wake_mask()` with enable or disable actions.

## Control flow
Module init first checks DMI. On a match, it registers a platform driver, creates a software fwnode from the matched property table, allocates a synthetic `surface_gpe` platform device, attaches the fwnode, and adds the device. Probe reads the `gpe` property, allocates driver data, marks the GPE as wake-capable, enables the GPE, and initially disables the wake mask. Suspend enables the wake mask; resume disables it. Remove restores the non-wakeup mask state and disables the GPE. Module exit unregisters the device, driver, and software node.

## Dependencies
The code depends on ACPI GPE APIs, DMI matching, platform devices, software nodes/property entries, and simple PM ops.

## Integration points
The integration is deliberately synthetic: DMI selects the correct GPE and creates the platform device, rather than relying on firmware enumeration. PM callbacks integrate with system suspend/resume. The module alias matches Microsoft Surface DMI strings.

## Risks
The GPE numbers are hard-coded from firmware knowledge, so incorrect DMI matching or new firmware revisions can misconfigure wake behavior. Probe failure paths must remove the software node and unregister the platform driver in the right order. A failure after enabling the GPE attempts to disable it, but unusual ACPI failures may still leave firmware wake state inconsistent until remove or reboot.

## Test/build signals
Build requires ACPI, DMI, and platform-device support. Runtime signals include DMI match or "no compatible Microsoft Surface device found", successful `gpe` property read, successful `acpi_mark_gpe_for_wake()`, `acpi_enable_gpe()`, and absence of ACPI exception logs during suspend and resume.
