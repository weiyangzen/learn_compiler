# Research: sources/linux/arch/sh/drivers/pci/ops-sh7786.c

## Purpose
PCI configuration-space access backend at `sources/linux/arch/sh/drivers/pci/ops-sh7786.c`. It implements how SH host bridges perform reads, writes, and error handling for a specific controller family.

## Important APIs/Data Structures
- Functions or entry points: `sh7786_pcie_config_access`, `sh7786_pcie_read`, `sh7786_pcie_write`.
- Data structures: `pci_ops`.

## Control Flow
The main flow is organized around `sh7786_pcie_config_access`, `sh7786_pcie_read`, `sh7786_pcie_write`. Callers enter through the public or static helper functions, which then touch registers, fill descriptor structures, or defer to architecture callbacks depending on the file's role.

## Dependencies
- Included headers: `<linux/kernel.h>`, `<linux/init.h>`, `<linux/pci.h>`, `<linux/io.h>`, `<linux/spinlock.h>`, `"pcie-sh7786.h"`.
- Observed subsystem dependencies: `IRQ core APIs`, `PCI core structures`.

## Integration Points
- Forms part of the SH PCI stack: host-controller drivers, access ops, generic scan logic, and board fixups must match each other's expectations.
- Call-level integration is visible through symbols such as `sh7786_pcie_config_access`, `sh7786_pcie_read`, `sh7786_pcie_write`.

## Risks
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.
- PCI controller mistakes can mis-size resources, corrupt config-space access, or route interrupts incorrectly across all downstream devices.

## Test/Build Signals
- Validation is mostly indirect through successful build integration and the absence of bring-up regressions on the targeted SH board or controller.
