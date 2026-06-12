# Research: sources/linux/include/acpi/acrestyp.h

## Purpose
`acrestyp.h` defines ACPICA's in-memory resource descriptor model for ACPI resource templates such as `_CRS`, `_PRS`, `_SRS`, and `_AEI`. It maps AML resource descriptors into C structs for interrupts, DMA, I/O, memory windows, GPIO, serial buses, pin configuration, clocks, and PCI routing.

## Important APIs/data structures
Important types include `acpi_rs_length`, `acpi_rsdesc_size`, `struct acpi_uuid`, `struct acpi_vendor_uuid`, descriptor structs such as `acpi_resource_irq`, `dma`, `io`, `fixed_io`, `memory24`, `memory32`, address16/32/64 variants, `extended_irq`, `generic_register`, `gpio`, I2C/SPI/UART/CSI2 serial bus resources, pin function/config/group resources, `clock_input`, `union acpi_resource_data`, `struct acpi_resource`, and `struct acpi_pci_routing_table`. Macros define resource attributes, descriptor type IDs, `ACPI_RS_SIZE()`, and `ACPI_NEXT_RESOURCE()`.

## Control flow
The header itself is declarative. Runtime resource flows parse AML buffers into linked-by-length `struct acpi_resource` records, iterate with `ACPI_NEXT_RESOURCE()`, dispatch on `resource->type`, and use the matching union member. Conversion APIs in `acpixf.h` expose this flow through `acpi_walk_resources()`, `acpi_buffer_to_resource()`, and `acpi_resource_to_address64()`.

## Dependencies
The file depends on ACPICA scalar types, `ACPI_UUID_LENGTH`, flexible-array helpers, pointer arithmetic macros, packing support, and native-word rounding macros. It conditionally uses `#pragma pack(1)` when misalignment support allows, because descriptors represent specification-defined packed data.

## Integration points
Linux ACPI resource parsing, IRQ routing, GPIO lookup, serial bus enumeration, pinctrl integration, DMA/I/O/memory window setup, and PCI routing all consume these structures. The public ACPICA resource APIs declared in `acpixf.h` operate directly on these types.

## Risks
Packed layout and descriptor length arithmetic are critical. Misusing the wrong union member for a `type`, trusting malformed firmware lengths, or mishandling flexible arrays can cause memory corruption or bad hardware configuration. Pointer fields such as `vendor_data`, `pin_table`, and resource source strings require correct ownership and lifetime from the parser.

## Test/build signals
Build signals include resource API consumers and packed-structure compilation across architectures. Runtime tests should parse representative `_CRS` buffers for IRQ, memory, GPIO, I2C, SPI, UART, pin, and clock descriptors; validate `ACPI_NEXT_RESOURCE()` traversal; and verify PCI routing table conversion.
