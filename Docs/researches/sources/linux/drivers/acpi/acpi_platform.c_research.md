# Research: sources/linux/drivers/acpi/acpi_platform.c

## Purpose
This file is the generic ACPI-to-platform-device bridge. It decides whether an ACPI device should materialize as a Linux `platform_device`, gathers ACPI resources, and handles dynamic removal notifications.

## Important APIs/Data Structures
The main exported API is `acpi_create_platform_device(struct acpi_device *adev, const struct property_entry *properties)`. Supporting pieces are `forbidden_id_list[]`, `acpi_platform_device_find_by_companion()`, `acpi_platform_fill_resource()`, `acpi_platform_resource_count()`, and the reconfiguration notifier `acpi_platform_notifier`.

## Control Flow
`acpi_create_platform_device()` first rejects ACPI nodes that already have a physical device (except some backlight cases), then checks the forbidden-ID list. Most forbidden IDs are always denied; the SMBus virtual device is only allowed when it has no `_CRS` resources. For ordinary `ACPI_BUS_TYPE_DEVICE` nodes, the function collects resources with `acpi_dev_get_resources()`, copies them into a `struct resource` array, and rewrites parent pointers relative to a PCI parent when appropriate. It then fills a `platform_device_info` with parent physical device, name, resources, ACPI fwnode, optional built-in properties, and DMA mask, and registers the platform device. `acpi_platform_init()` registers a notifier so ACPI device removal events can unregister the matching platform device.

## Dependencies
The file depends on ACPI enumeration state, platform bus registration, generic resource parsing, fwnode support, DMA capability checks, and optional PCI parent lookups.

## Integration Points
Many other ACPI files in this directory rely on this helper, notably `acpi_apd.c` and drivers matching ACPI IDs via platform bus. It is also an integration point with ACPI reconfiguration notifications.

## Risks
Filtering mistakes here change which ACPI devices become platform devices across the system. Resource parenting against PCI relies on finding matching parent resources, and failures could degrade downstream resource bookkeeping. The function allocates and frees the resource array manually around registration.

## Test/Build Signals
This file is built into core ACPI via `acpi-y += acpi_platform.o`. Runtime checks include expected platform-device creation for ACPI-enumerated devices, proper omission of forbidden IDs, correct resource propagation, and clean device unregister on ACPI removal notifications.
