# Research: sources/linux/drivers/base/physical_location.c

## Purpose
This file exposes an ACPI-derived physical location description for devices through sysfs. It translates ACPI `_PLD` information into a small kernel-side `physical_location` object and publishes readable attributes such as panel, vertical position, and dock/lid presence.

## Important APIs/Data Structures
- `dev_add_physical_location(struct device *dev)`: allocates and populates `dev->physical_location` from ACPI PLD data.
- `dev_attr_physical_location_group`: sysfs attribute group named `physical_location`.
- Attribute readers:
  `panel_show()`, `vertical_position_show()`, `horizontal_position_show()`, `dock_show()`, `lid_show()`.
- Uses `struct acpi_pld_info` as the input description and the device’s embedded `physical_location` storage as the persistent copy.

## Control Flow
- `dev_add_physical_location()` first checks that the device has an ACPI companion.
- It requests ACPI physical location data via `acpi_get_physical_device_location()`.
- On success it allocates `dev->physical_location`, copies the PLD fields it exposes, frees the ACPI-owned PLD buffer, and returns `true`.
- The sysfs show functions convert enum-like PLD values into stable strings and emit them under the `physical_location` directory.
- Unknown or unrecognized values are normalized to `"unknown"` rather than surfacing raw numeric encodings.

## Dependencies
- ACPI device plumbing: `has_acpi_companion()`, `ACPI_HANDLE()`, `acpi_get_physical_device_location()`, `ACPI_FREE()`.
- Sysfs attribute helpers and `sysfs_emit()`.
- `str_yes_no()` from `linux/string_choices.h` for boolean attributes.
- The companion declarations in `physical_location.h`.

## Integration Points
- Intended to be called during device setup by core or subsystem code that wants to add the `physical_location` sysfs group when ACPI location data exists.
- Publishes user-visible hardware placement hints that can be consumed by inventory, diagnostics, or platform-management tooling.
- Relies on `dev->physical_location` being attached to the generic `struct device`, so the attribute group can be shared across subsystems.

## Risks
- The feature is entirely ACPI-dependent; non-ACPI devices or devices without valid PLD data are silently unsupported.
- The code copies only a subset of PLD fields, so consumers should not treat the sysfs directory as a complete PLD export.
- Callers must ensure the attribute group is only used when `dev->physical_location` exists; the show paths assume it is populated.

## Test/Build Signals
- Runtime validation is straightforward:
  create a device with ACPI PLD data, call `dev_add_physical_location()`, and inspect `/sys/.../physical_location/`.
- Useful visible outputs are the string mappings for panel and position enums plus yes/no rendering for `dock` and `lid`.
- Build inclusion is tied to ACPI support via the companion header’s config guards.
