# Research: sources/linux/drivers/acpi/resource.c

## Purpose
This file translates ACPI resource descriptors into generic Linux `struct resource` and `resource_entry` objects. It is the ACPI-side foundation for memory, I/O, IRQ, DMA, window, and consumer lookup handling.

## Important APIs/Data Structures
- Descriptor-specific extractors are `acpi_dev_resource_memory()`, `acpi_dev_resource_io()`, `acpi_dev_resource_address_space()`, `acpi_dev_resource_ext_address_space()`, and `acpi_dev_resource_interrupt()`.
- `acpi_dev_irq_flags()` and `acpi_dev_get_irq_type()` convert ACPI trigger/polarity metadata into Linux IRQ/resource flags.
- `struct res_proc_context` carries list-building state while walking resources.
- `acpi_dev_get_resources()`, `acpi_dev_get_dma_resources()`, and `acpi_dev_get_memory_resources()` are the main public list builders.
- `acpi_resource_consumer()` searches all ACPI devices for one whose `_CRS` consumes a supplied resource.

## Control Flow
- Low-level helpers validate resource lengths, compute flags, and populate `struct resource` or `struct resource_win`.
- IRQ resources are special: legacy `IRQ()` descriptors may receive MADT/DMI-based override rewriting before the GSI is registered with `acpi_register_gsi()`.
- `__acpi_dev_get_resources()` checks the target method, initializes a context, and walks ACPI resources through `acpi_dev_process_resource()`.
- `acpi_dev_process_resource()` optionally runs a caller preprocessor, then tries memory, I/O, address-space, and interrupt conversion in sequence, appending successful conversions to the output list.
- Consumer lookup uses `acpi_get_devices()` and re-parses each candidate `_CRS` until one contains the searched resource.

## Dependencies
- Depends on ACPICA resource walking/conversion helpers, Linux resource list utilities, IRQ registration, and DMI quirk matching.
- x86 builds add extra I/O-space validation and legacy IRQ override policy.

## Integration Points
- Widely used by ACPI-enumerated device drivers that need `_CRS` or `_DMA` translated into Linux resources.
- IRQ override policy ties ACPI resources to MADT override information and platform DMI quirks.
- Resource-consumer lookup lets other kernel code resolve ownership relationships from arbitrary resources back to ACPI devices.

## Risks
- Firmware bugs are common in `_CRS`, so the file intentionally accepts some inconsistent descriptors; that keeps systems working but complicates strict validation.
- IRQ override logic is platform-sensitive and can break devices like PS/2 controllers if the wrong source of truth is chosen.
- List-building abort paths must free partially built lists; any future edits around `acpi_walk_resources()` need to preserve that cleanup.

## Test/Build Signals
- `CONFIG_ACPI_GENERIC_GSI` and `CONFIG_X86` materially alter IRQ parsing and I/O-resource validation.
- DMI tables for IRQ overrides are regression-sensitive and should be preserved across refactors.
- Good coverage includes `_CRS` with mixed resource types, `_DMA`, extended IRQ descriptors, and malformed/unassigned descriptors.
