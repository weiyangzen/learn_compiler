# Research: sources/linux/drivers/firmware/google/coreboot_table.c

## Purpose
Provides a coreboot bus by mapping the coreboot table, turning table entries into Linux devices, and letting tag-specific drivers bind.

## Important APIs/data structures
Defines `coreboot_table_header`, `coreboot_bus_type`, and exports `__coreboot_driver_register()` plus `coreboot_driver_unregister()`. Populated devices carry raw coreboot table entries in `struct coreboot_device`.

## Control flow
Subsys init registers the coreboot bus and platform driver. Probe maps a memory resource, validates `LBIO`, remaps the full table, iterates entries, allocates a coreboot device for each entry, names CBMEM entries specially, and registers devices. Remove unregisters all devices on the bus.

## Dependencies
Uses platform resources, memremap, ACPI match IDs `GOOGCB00`/`BOOT0000`, OF compatible `coreboot`, module device tables, and the local coreboot header.

## Integration points
Foundation for Google CBMEM, framebuffer, memconsole-coreboot, and VPD drivers. Device modalias is `coreboot:t%08X`.

## Risks
Only limited table validation is performed: signature and per-entry minimum size. Bad firmware lengths or malformed entries can prevent population or create misleading devices.

## Test/build signals
Built with `CONFIG_GOOGLE_COREBOOT_TABLE`. Runtime should show a registered `coreboot` bus and devices for table entries when ACPI/DT supplies the table resource.
