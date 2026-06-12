# Research: sources/linux/arch/sh/drivers/pci/pci-sh4.h

## Purpose
Header for the SH PCI host-controller family in `sources/linux/arch/sh/drivers/pci/pci-sh4.h`. It collects register definitions, helper macros, and data layouts shared by the matching controller driver.

## Important APIs/Data Structures
- Functions or entry points: `pci_write_reg`, `pci_read_reg`.
- Data structures: `sh4_pci_address_space`, `sh4_pci_address_map`.
- Key macros or constants: `__PCI_SH4_H`, `SH4_PCICR`, `SH4_PCICR_PREFIX`, `SH4_PCICR_FTO`, `SH4_PCICR_TRSB`, `SH4_PCICR_BSWP`, `SH4_PCICR_PLUP`, `SH4_PCICR_ARBM`, ....

## Control Flow
The main flow is organized around `pci_write_reg`, `pci_read_reg`. Callers enter through the public or static helper functions, which then touch registers, fill descriptor structures, or defer to architecture callbacks depending on the file's role.

## Dependencies
- Included headers: `"pci-sh7780.h"`, `"pci-sh7751.h"`, `<asm/io.h>`.
- Observed subsystem dependencies: `MMIO register access`, `DMA subsystem types`, `PCI core structures`.

## Integration Points
- Forms part of the SH PCI stack: host-controller drivers, access ops, generic scan logic, and board fixups must match each other's expectations.
- Call-level integration is visible through symbols such as `pci_write_reg`, `pci_read_reg`.

## Risks
- Direct register programming makes ordering, address constants, and bit definitions critical; a single wrong value can break board bring-up or hang the bus.
- DMA paths are concurrency-sensitive: stale residue tracking, ownership bugs, or bad address programming can corrupt memory outside the requesting device.
- PCI controller mistakes can mis-size resources, corrupt config-space access, or route interrupts incorrectly across all downstream devices.

## Test/Build Signals
- Validation is mostly indirect through successful build integration and the absence of bring-up regressions on the targeted SH board or controller.
