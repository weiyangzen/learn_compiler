# Research: sources/linux/arch/sh/drivers/pci/fixups-sdk7786.c

## Purpose
Board-specific PCI fixup logic for `sources/linux/arch/sh/drivers/pci/fixups-sdk7786.c`. It corrects IRQ routing or resource descriptors after generic PCI discovery but before drivers consume the devices.

## Important APIs/Data Structures
- Functions or entry points: `pcibios_setup`, `sdk7786_pci_init`.
- Key macros or constants: `pr_fmt(fmt)`.

## Control Flow
Initialization is anchored by initcall hooks such as `sdk7786_pci_init`. Within the file, the main callable steps revolve around `pcibios_setup`, `sdk7786_pci_init`, with early setup registering devices, IRQ paths, or helper tables before generic subsystems probe.

## Dependencies
- Included headers: `<linux/init.h>`, `<linux/kernel.h>`, `<linux/pci.h>`, `<mach/fpga.h>`.
- Observed subsystem dependencies: `PCI core structures`.

## Integration Points
- Forms part of the SH PCI stack: host-controller drivers, access ops, generic scan logic, and board fixups must match each other's expectations.
- Call-level integration is visible through symbols such as `pcibios_setup`, `sdk7786_pci_init`.

## Risks
- PCI controller mistakes can mis-size resources, corrupt config-space access, or route interrupts incorrectly across all downstream devices.

## Test/Build Signals
- Initcall presence (`sdk7786_pci_init`) means boot logs and successful subsystem registration are the first runtime checks.
- The source emits `printk`/`pr_*` diagnostics, so boot logs can confirm whether its setup path ran and whether controller state looked sane.
