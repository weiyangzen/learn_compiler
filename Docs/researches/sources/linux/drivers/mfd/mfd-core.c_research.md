# Research: sources/linux/drivers/mfd/mfd-core.c

## Purpose
This file is the generic Linux MFD core implementation. It converts `struct mfd_cell` descriptions into platform child devices, assigns resources and firmware nodes, manages regulator supply aliases, and provides managed and unmanaged removal helpers.

## Important APIs and Data Structures
Public APIs are `mfd_add_devices()`, `mfd_remove_devices()`, `mfd_remove_devices_late()`, and `devm_mfd_add_devices()`. Internal `mfd_add_device()` performs per-cell creation. `struct mfd_of_node_entry` tracks OF child nodes already assigned to MFD platform devices, protected by `mfd_of_node_mutex`. `mfd_dev_type` identifies MFD-created platform devices. ACPI helpers map child firmware nodes using `struct mfd_cell_acpi_match`.

## Control Flow
`mfd_add_devices()` iterates cells and calls `mfd_add_device()`; on failure it removes already-added children. Per-device flow allocates a platform device, duplicates the cell, allocates resources, sets parent DMA fields, registers regulator supply aliases, optionally matches an OF child node by compatible and `reg`, attaches ACPI/software nodes, translates memory and IRQ resources, checks ACPI conflicts, adds resources, and registers the platform device. Removal walks children in reverse order and unregisters MFD devices up to a dependency level. The devm wrapper registers a device resource that calls `mfd_remove_devices()` on parent detach.

## Dependencies
The file depends on platform devices, OF/ACPI/fwnode APIs, regulator consumer aliases, IRQ domains, runtime PM, and the public MFD core header.

## Integration Points
All drivers in this group that call `mfd_add_devices()` or `devm_mfd_add_devices()` rely on this file to create child platform devices and map IRQ resources via either a legacy `irq_base` or an `irq_domain`.

## Risks
OF node tracking is global, so incorrect cleanup can block later child matches. IRQ resource mapping with an IRQ domain warns but cannot map ranges, only single IRQ resources. Disabled OF children are treated as success without child creation. A cell with mismatched `of_compatible` may still register a platform device after warning if no node is found.

## Test and Build Signals
This file is core infrastructure. Build coverage comes from many MFD drivers. Runtime validation should include OF child matching by compatible and `reg`, ACPI child matching, IRQ domain resource mapping, supply alias cleanup, devm cleanup on probe failure, and dependency-level late removal.
