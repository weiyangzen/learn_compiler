# Research: sources/linux/arch/sh/drivers/pci/pci-dreamcast.c

## Purpose
Core PCI support for the SuperH architecture at `sources/linux/arch/sh/drivers/pci/pci-dreamcast.c`. The file participates in bus discovery, host-controller setup, or board-specific adjustments.

## Important APIs/Data Structures
- Functions or entry points: `gapspci_init`.
- Data structures: `resource`, `pci_channel`.

## Control Flow
Initialization is anchored by initcall hooks such as `gapspci_init`. Within the file, the main callable steps revolve around `gapspci_init`, with early setup registering devices, IRQ paths, or helper tables before generic subsystems probe.

## Dependencies
- Included headers: `<linux/sched.h>`, `<linux/kernel.h>`, `<linux/param.h>`, `<linux/interrupt.h>`, `<linux/init.h>`, `<linux/irq.h>`, `<linux/pci.h>`, `<linux/module.h>`, ....
- Observed subsystem dependencies: `IRQ core APIs`, `DMA subsystem types`, `PCI core structures`.

## Integration Points
- Forms part of the SH PCI stack: host-controller drivers, access ops, generic scan logic, and board fixups must match each other's expectations.
- Call-level integration is visible through symbols such as `gapspci_init`.

## Risks
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.
- DMA paths are concurrency-sensitive: stale residue tracking, ownership bugs, or bad address programming can corrupt memory outside the requesting device.
- PCI controller mistakes can mis-size resources, corrupt config-space access, or route interrupts incorrectly across all downstream devices.

## Test/Build Signals
- Initcall presence (`gapspci_init`) means boot logs and successful subsystem registration are the first runtime checks.
