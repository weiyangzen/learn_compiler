# Research: sources/linux/arch/sh/drivers/pci/fixups-dreamcast.c

## Purpose
Board-specific PCI fixup logic for `sources/linux/arch/sh/drivers/pci/fixups-dreamcast.c`. It corrects IRQ routing or resource descriptors after generic PCI discovery but before drivers consume the devices.

## Important APIs/Data Structures
- Functions or entry points: `gapspci_fixup_resources`, `pcibios_map_platform_irq`.

## Control Flow
The main flow is organized around `gapspci_fixup_resources`, `pcibios_map_platform_irq`. Callers enter through the public or static helper functions, which then touch registers, fill descriptor structures, or defer to architecture callbacks depending on the file's role.

## Dependencies
- Included headers: `<linux/sched.h>`, `<linux/kernel.h>`, `<linux/param.h>`, `<linux/interrupt.h>`, `<linux/init.h>`, `<linux/irq.h>`, `<linux/pci.h>`, `<linux/dma-map-ops.h>`, ....
- Observed subsystem dependencies: `IRQ core APIs`, `DMA subsystem types`, `PCI core structures`, `platform-device registration`.

## Integration Points
- Forms part of the SH PCI stack: host-controller drivers, access ops, generic scan logic, and board fixups must match each other's expectations.
- Call-level integration is visible through symbols such as `gapspci_fixup_resources`, `pcibios_map_platform_irq`.

## Risks
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.
- DMA paths are concurrency-sensitive: stale residue tracking, ownership bugs, or bad address programming can corrupt memory outside the requesting device.
- PCI controller mistakes can mis-size resources, corrupt config-space access, or route interrupts incorrectly across all downstream devices.

## Test/Build Signals
- The source emits `printk`/`pr_*` diagnostics, so boot logs can confirm whether its setup path ran and whether controller state looked sane.
