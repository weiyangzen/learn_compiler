# Research: sources/linux/drivers/pci/iomap.c

## Purpose
This file provides default PCI BAR mapping helpers that return `__iomem` cookies for MMIO or I/O port resources, plus a default unmap implementation for architectures that request it.

## Important APIs and Data Structures
The exported APIs are `pci_iomap_range()`, `pci_iomap_wc_range()`, `pci_iomap()`, `pci_iomap_wc()`, and conditionally `pci_iounmap()`. They use PCI resource accessors for BAR start, length, and flags.

## Control Flow
Range mapping validates the BAR index, checks resource start and offset, clips length by `maxlen`, and maps either I/O port resources through `__pci_ioport_map()` or memory resources through `ioremap()`. Write-combining range mapping rejects I/O resources and maps memory with `ioremap_wc()`. The non-range helpers call the range versions with offset zero. The default unmap skips fixed generic I/O port mappings and otherwise calls `iounmap()`.

## Dependencies
The file depends on PCI resource helpers, generic I/O mapping APIs, architecture macros such as `ARCH_WANTS_GENERIC_PCI_IOUNMAP` and `ARCH_HAS_GENERIC_IOPORT_MAP`, and `pci_bar_index_is_valid()` from `pci.h`.

## Integration Points
PCI device drivers use these helpers to map device BARs without hand-coding MMIO versus PIO details. Architectures may provide their own `pci_iounmap()` or rely on this default implementation.

## Risks
Mapping fails silently with `NULL` for invalid BARs, zero starts, offsets beyond resource length, unsupported resource flags, or write-combining I/O ports. The default `pci_iounmap()` intentionally preserves legacy architecture behavior and may not suit architectures with nonstandard I/O-port mapping rules.

## Test and Build Signals
Build signals depend on architecture mapping configuration. Runtime tests include mapping full and partial MMIO BARs, write-combining memory BARs, I/O port BARs, invalid BAR rejection, and correct unmap behavior on architectures using the generic implementation.
