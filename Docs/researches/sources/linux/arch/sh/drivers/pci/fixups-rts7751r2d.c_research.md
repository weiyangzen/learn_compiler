# Research: sources/linux/arch/sh/drivers/pci/fixups-rts7751r2d.c

## Purpose
Board-specific PCI fixup logic for `sources/linux/arch/sh/drivers/pci/fixups-rts7751r2d.c`. It corrects IRQ routing or resource descriptors after generic PCI discovery but before drivers consume the devices.

## Important APIs/Data Structures
- Functions or entry points: `pcibios_map_platform_irq`, `pci_fixup_pcic`.
- Key macros or constants: `PCIMCR_MRSET_OFF`, `PCIMCR_RFSH_OFF`.

## Control Flow
The main flow is organized around `pcibios_map_platform_irq`, `pci_fixup_pcic`. Callers enter through the public or static helper functions, which then touch registers, fill descriptor structures, or defer to architecture callbacks depending on the file's role.

## Dependencies
- Included headers: `<linux/pci.h>`, `<mach/lboxre2.h>`, `<mach/r2d.h>`, `"pci-sh4.h"`, `<generated/machtypes.h>`.
- Observed subsystem dependencies: `MMIO register access`, `IRQ core APIs`, `PCI core structures`, `platform-device registration`.

## Integration Points
- Forms part of the SH PCI stack: host-controller drivers, access ops, generic scan logic, and board fixups must match each other's expectations.
- Call-level integration is visible through symbols such as `pcibios_map_platform_irq`, `pci_fixup_pcic`.

## Risks
- Direct register programming makes ordering, address constants, and bit definitions critical; a single wrong value can break board bring-up or hang the bus.
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.
- PCI controller mistakes can mis-size resources, corrupt config-space access, or route interrupts incorrectly across all downstream devices.

## Test/Build Signals
- Validation is mostly indirect through successful build integration and the absence of bring-up regressions on the targeted SH board or controller.
