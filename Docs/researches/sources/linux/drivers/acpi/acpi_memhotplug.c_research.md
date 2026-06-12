# Research: sources/linux/drivers/acpi/acpi_memhotplug.c

## Purpose
This file implements ACPI memory-device enumeration and hotplug handling for devices with HID `PNP0C80`. It discovers firmware-described ranges, onlines them into the kernel memory map, binds corresponding memory blocks to the ACPI device, and removes them on detach.

## Important APIs/Data Structures
`struct acpi_memory_info` describes one contiguous memory range plus cache/write-protect attributes and an `enabled` bit. `struct acpi_memory_device` owns the ACPI device, list of ranges, and memory-group ID. Core routines are `acpi_memory_get_resource()`, `acpi_memory_get_device_resources()`, `acpi_memory_check_device()`, `acpi_memory_enable_device()`, `acpi_memory_remove_memory()`, `acpi_memory_device_add()`, and `acpi_memory_hotplug_init()`.

## Control Flow
When hotplug support is enabled, `acpi_memory_hotplug_init()` registers a scan handler with hotplug enabled unless the `acpi_no_memhotplug` boot param disabled active attachment. On attach, the driver allocates `struct acpi_memory_device`, walks `_CRS` to collect and merge adjacent memory ranges, checks `_STA`, registers a static memory group sized for the total range set, and iterates the ranges calling `__add_memory()` with `MHP_MEMMAP_ON_MEMORY`. Successfully added or already-present ranges are bound back to ACPI via `walk_memory_blocks()`/`acpi_bind_one()`. Removal unbinds blocks, calls `__remove_memory()`, and frees state.

## Dependencies
The file depends on ACPI scan infrastructure, ACPI resource walking, the memory hotplug core, memory-group helpers, and ACPI device binding helpers from `internal.h`.

## Integration Points
Firmware integration is through `_CRS` and `_STA` on `PNP0C80` devices. Kernel integration points are memory hotplug add/remove flows and the sysfs-visible memory block objects that are bound to the ACPI device.

## Risks
The file explicitly notes there is no rollback for partially successful add flows. If one range in a multi-range device succeeds and later ones fail, cleanup is incomplete by design. It also treats `-EEXIST` from `__add_memory()` as success for binding purposes. The `acpi_no_memhotplug` mode still registers a handler but disables attach work, which can be surprising if someone expects full omission.

## Test/Build Signals
This file is always compiled when `CONFIG_ACPI` is on, but active behavior is gated by `CONFIG_ACPI_HOTPLUG_MEMORY`. Runtime checks include presence of `PNP0C80` devices, `_CRS` parsing, successful `__add_memory()` calls, memory-block bindings, detach cleanup, and the boot parameter path disabling active hotplug.
