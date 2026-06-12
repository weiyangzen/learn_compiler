# Research: sources/linux/include/linux/mfd/core.h

## Purpose
This header declares the generic Linux MFD core interface for describing child devices, registering/removing them, and retrieving the originating MFD cell from a platform device.

## Important APIs/data structures
- `MFD_RES_SIZE()` and `MFD_CELL_*` macros initialize `struct mfd_cell` entries for common OF, OF-reg, ACPI, resource-only, and name-only cases.
- `MFD_DEP_LEVEL_NORMAL` and `MFD_DEP_LEVEL_HIGH` represent child dependency ordering hints.
- `struct mfd_cell_acpi_match` describes ACPI PNP ID or ADR matching.
- `struct mfd_cell` describes each child: name, ID, suspend/resume hooks, platform data, ACPI/OF/software-node matching, resources, conflict behavior, runtime PM behavior, and parent regulator-supply remapping.
- `mfd_get_cell()` returns `pdev->mfd_cell` for a generated child.
- `mfd_add_devices()`, `devm_mfd_add_devices()`, `mfd_add_hotplug_devices()`, `mfd_remove_devices()`, and `mfd_remove_devices_late()` are the lifecycle APIs.

## Control flow
Parent MFD drivers build an array of `struct mfd_cell` entries and call `mfd_add_devices()` or the devm variant. The MFD core creates platform devices, attaches resources/platform data and matching metadata, and later removes children via the remove helpers. Child drivers can call `mfd_get_cell()` to recover cell metadata.

## Dependencies
The header includes `<linux/platform_device.h>` and forward-declares `struct irq_domain` and `struct software_node`. It integrates with platform devices, resources, OF/ACPI matching, IRQ domains, runtime PM, and regulator supply lookup.

## Integration points
Almost every chip-specific MFD core uses `struct mfd_cell` arrays to spawn child devices. Child drivers rely on resource lists, platform data, OF/ACPI matching fields, and parent supply remapping defined here.

## Risks
`MFD_RES_SIZE(arr)` assumes `arr` is an actual resource array, not a pointer; using it on a pointer yields an incorrect resource count. `platform_data` is copied based on `pdata_size`, so mismatched sizes can truncate or overread data. `ignore_resource_conflicts` and parent-supply remapping should be used sparingly because they change global resource and regulator behavior.

## Test/build signals
Compile a range of MFD parents using each cell macro. Runtime signals include correct child platform-device creation, resource counts, OF/ACPI matching, child suspend/resume invocation, parent-supply remapping, hotplug add/remove behavior, and devm cleanup on probe failure.
