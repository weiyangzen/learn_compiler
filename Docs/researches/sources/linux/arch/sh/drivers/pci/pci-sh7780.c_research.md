# Research: sources/linux/arch/sh/drivers/pci/pci-sh7780.c

## Purpose
Core PCI support for the SuperH architecture at `sources/linux/arch/sh/drivers/pci/pci-sh7780.c`. The file participates in bus discovery, host-controller setup, or board-specific adjustments.

## Important APIs/Data Structures
- Functions or entry points: `sh7780_pci_err_irq`, `sh7780_pci_serr_irq`, `sh7780_pci_setup_irqs`, `sh7780_pci_teardown_irqs`, `sh7780_pci66_init`, `sh7780_pci_init`.
- Data structures: `resource`, `pci_channel`, `pci_errors`.

## Control Flow
Initialization is anchored by initcall hooks such as `sh7780_pci_init`. Within the file, the main callable steps revolve around `sh7780_pci_err_irq`, `sh7780_pci_serr_irq`, `sh7780_pci_setup_irqs`, `sh7780_pci_teardown_irqs`, `sh7780_pci66_init`, `sh7780_pci_init`, with early setup registering devices, IRQ paths, or helper tables before generic subsystems probe.

## Dependencies
- Included headers: `<linux/types.h>`, `<linux/kernel.h>`, `<linux/init.h>`, `<linux/pci.h>`, `<linux/interrupt.h>`, `<linux/timer.h>`, `<linux/irq.h>`, `<linux/errno.h>`, ....
- Observed subsystem dependencies: `MMIO register access`, `IRQ core APIs`, `DMA subsystem types`, `PCI core structures`.

## Integration Points
- Forms part of the SH PCI stack: host-controller drivers, access ops, generic scan logic, and board fixups must match each other's expectations.
- Call-level integration is visible through symbols such as `sh7780_pci_err_irq`, `sh7780_pci_serr_irq`, `sh7780_pci_setup_irqs`, `sh7780_pci_teardown_irqs`, `sh7780_pci66_init`, ....

## Risks
- Direct register programming makes ordering, address constants, and bit definitions critical; a single wrong value can break board bring-up or hang the bus.
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.
- DMA paths are concurrency-sensitive: stale residue tracking, ownership bugs, or bad address programming can corrupt memory outside the requesting device.
- PCI controller mistakes can mis-size resources, corrupt config-space access, or route interrupts incorrectly across all downstream devices.

## Test/Build Signals
- Initcall presence (`sh7780_pci_init`) means boot logs and successful subsystem registration are the first runtime checks.
- The source emits `printk`/`pr_*` diagnostics, so boot logs can confirm whether its setup path ran and whether controller state looked sane.
