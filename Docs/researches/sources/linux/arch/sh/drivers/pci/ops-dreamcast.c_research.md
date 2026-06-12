# Research: sources/linux/arch/sh/drivers/pci/ops-dreamcast.c

## Purpose
PCI configuration-space access backend at `sources/linux/arch/sh/drivers/pci/ops-dreamcast.c`. It implements how SH host bridges perform reads, writes, and error handling for a specific controller family.

## Important APIs/Data Structures
- Functions or entry points: `gapspci_config_access`, `gapspci_read`, `gapspci_write`.
- Data structures: `pci_ops`.

## Control Flow
The main flow is organized around `gapspci_config_access`, `gapspci_read`, `gapspci_write`. Callers enter through the public or static helper functions, which then touch registers, fill descriptor structures, or defer to architecture callbacks depending on the file's role.

## Dependencies
- Included headers: `<linux/sched.h>`, `<linux/kernel.h>`, `<linux/param.h>`, `<linux/interrupt.h>`, `<linux/init.h>`, `<linux/irq.h>`, `<linux/pci.h>`, `<linux/module.h>`, ....
- Observed subsystem dependencies: `IRQ core APIs`, `PCI core structures`.

## Integration Points
- Forms part of the SH PCI stack: host-controller drivers, access ops, generic scan logic, and board fixups must match each other's expectations.
- Call-level integration is visible through symbols such as `gapspci_config_access`, `gapspci_read`, `gapspci_write`.

## Risks
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.
- PCI controller mistakes can mis-size resources, corrupt config-space access, or route interrupts incorrectly across all downstream devices.

## Test/Build Signals
- Validation is mostly indirect through successful build integration and the absence of bring-up regressions on the targeted SH board or controller.
