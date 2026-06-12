# Research: sources/linux/arch/sh/drivers/pci/pci.c

## Purpose
Core PCI support for the SuperH architecture at `sources/linux/arch/sh/drivers/pci/pci.c`. The file participates in bus discovery, host-controller setup, or board-specific adjustments.

## Important APIs/Data Structures
- Functions or entry points: `pcibios_scanbus`, `register_pci_controller`, `pcibios_init`, `pcibios_align_resource`, `pcibios_bus_report_status_early`, `pcibios_bus_report_status`, `list_for_each_entry`, `pcibios_report_status`, ....
- Exported symbols: `pci_iounmap`, `PCIBIOS_MIN_IO`, `PCIBIOS_MIN_MEM`.

## Control Flow
Initialization is anchored by initcall hooks such as `pcibios_init`. Within the file, the main callable steps revolve around `pcibios_scanbus`, `register_pci_controller`, `pcibios_init`, `pcibios_align_resource`, `pcibios_bus_report_status_early`, `pcibios_bus_report_status`, ..., with early setup registering devices, IRQ paths, or helper tables before generic subsystems probe.

## Dependencies
- Included headers: `<linux/kernel.h>`, `<linux/mm.h>`, `<linux/pci.h>`, `<linux/init.h>`, `<linux/types.h>`, `<linux/io.h>`, `<linux/mutex.h>`, `<linux/spinlock.h>`, ....
- Observed subsystem dependencies: `IRQ core APIs`, `PCI core structures`, `platform-device registration`.

## Integration Points
- Forms part of the SH PCI stack: host-controller drivers, access ops, generic scan logic, and board fixups must match each other's expectations.
- Call-level integration is visible through symbols such as `pci_iounmap`, `PCIBIOS_MIN_IO`, `PCIBIOS_MIN_MEM`.

## Risks
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.
- PCI controller mistakes can mis-size resources, corrupt config-space access, or route interrupts incorrectly across all downstream devices.

## Test/Build Signals
- Initcall presence (`pcibios_init`) means boot logs and successful subsystem registration are the first runtime checks.
- The source emits `printk`/`pr_*` diagnostics, so boot logs can confirm whether its setup path ran and whether controller state looked sane.
- Exported symbols imply link-time consumers across the architecture; unresolved-symbol or modpost failures are immediate integration signals.
