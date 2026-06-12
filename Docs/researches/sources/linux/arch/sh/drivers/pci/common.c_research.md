# Research: sources/linux/arch/sh/drivers/pci/common.c

## Purpose
Core PCI support for the SuperH architecture at `sources/linux/arch/sh/drivers/pci/common.c`. The file participates in bus discovery, host-controller setup, or board-specific adjustments.

## Important APIs/Data Structures
- Functions or entry points: `EARLY_PCI_OP`, `pcibios_enable_err`, `pcibios_enable_serr`, `pcibios_enable_timers`, `pcibios_handle_status_errors`.
- Key macros or constants: `EARLY_PCI_OP(rw, size, type)`.

## Control Flow
The main flow is organized around `EARLY_PCI_OP`, `pcibios_enable_err`, `pcibios_enable_serr`, `pcibios_enable_timers`, `pcibios_handle_status_errors`. Callers enter through the public or static helper functions, which then touch registers, fill descriptor structures, or defer to architecture callbacks depending on the file's role.

## Dependencies
- Included headers: `<linux/pci.h>`, `<linux/interrupt.h>`, `<linux/timer.h>`, `<linux/kernel.h>`.
- Observed subsystem dependencies: `IRQ core APIs`, `PCI core structures`.

## Integration Points
- Forms part of the SH PCI stack: host-controller drivers, access ops, generic scan logic, and board fixups must match each other's expectations.
- Call-level integration is visible through symbols such as `EARLY_PCI_OP`, `pcibios_enable_err`, `pcibios_enable_serr`, `pcibios_enable_timers`, `pcibios_handle_status_errors`.

## Risks
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.
- PCI controller mistakes can mis-size resources, corrupt config-space access, or route interrupts incorrectly across all downstream devices.

## Test/Build Signals
- The source emits `printk`/`pr_*` diagnostics, so boot logs can confirm whether its setup path ran and whether controller state looked sane.
