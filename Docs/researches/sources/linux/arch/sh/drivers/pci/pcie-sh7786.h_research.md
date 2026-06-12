# Research: sources/linux/arch/sh/drivers/pci/pcie-sh7786.h

## Purpose
PCIe host-controller support for SH7786 in `sources/linux/arch/sh/drivers/pci/pcie-sh7786.h`. It handles register definitions and controller bring-up for the PCI Express block.

## Important APIs/Data Structures
- Functions or entry points: `pci_write_reg`, `pci_read_reg`.
- Key macros or constants: `__PCI_SH7786_H`, `SH4A_PCIE_SPW_BASE`, `SH4A_PCIE_SPW_BASE1`, `SH4A_PCIE_SPW_BASE2`, `SH4A_PCIE_SPW_BASE_LEN`, `SH4A_PCI_CNFG_BASE`, `SH4A_PCI_CNFG_BASE1`, `SH4A_PCI_CNFG_BASE2`, ....

## Control Flow
The main flow is organized around `pci_write_reg`, `pci_read_reg`. Callers enter through the public or static helper functions, which then touch registers, fill descriptor structures, or defer to architecture callbacks depending on the file's role.

## Dependencies
- Observed subsystem dependencies: `MMIO register access`, `IRQ core APIs`, `DMA subsystem types`, `PCI core structures`.

## Integration Points
- Forms part of the SH PCI stack: host-controller drivers, access ops, generic scan logic, and board fixups must match each other's expectations.
- Call-level integration is visible through symbols such as `pci_write_reg`, `pci_read_reg`.

## Risks
- Direct register programming makes ordering, address constants, and bit definitions critical; a single wrong value can break board bring-up or hang the bus.
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.
- DMA paths are concurrency-sensitive: stale residue tracking, ownership bugs, or bad address programming can corrupt memory outside the requesting device.
- PCI controller mistakes can mis-size resources, corrupt config-space access, or route interrupts incorrectly across all downstream devices.

## Test/Build Signals
- Validation is mostly indirect through successful build integration and the absence of bring-up regressions on the targeted SH board or controller.
