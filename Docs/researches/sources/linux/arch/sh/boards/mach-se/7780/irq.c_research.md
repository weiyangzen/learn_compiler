# Research: sources/linux/arch/sh/boards/mach-se/7780/irq.c

## Purpose
Board-support source for the SolutionEngine family at `sources/linux/arch/sh/boards/mach-se/7780/irq.c`. It wires platform devices, IRQ routing, or board-specific initialization for a concrete SH reference board.

## Important APIs/Data Structures
- Functions or entry points: `init_se7780_IRQ`.
- Key macros or constants: `INTC_BASE`, `INTC_ICR1`.

## Control Flow
The main flow is organized around `init_se7780_IRQ`. Callers enter through the public or static helper functions, which then touch registers, fill descriptor structures, or defer to architecture callbacks depending on the file's role.

## Dependencies
- Included headers: `<linux/init.h>`, `<linux/irq.h>`, `<linux/interrupt.h>`, `<linux/io.h>`, `<mach-se/mach/se7780.h>`.
- Observed subsystem dependencies: `MMIO register access`, `IRQ core APIs`, `PCI core structures`.

## Integration Points
- Integrates the SolutionEngine 7780 board build with its `setup.c` and `irq.c` support files.
- Call-level integration is visible through symbols such as `init_se7780_IRQ`.

## Risks
- Direct register programming makes ordering, address constants, and bit definitions critical; a single wrong value can break board bring-up or hang the bus.
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.
- PCI controller mistakes can mis-size resources, corrupt config-space access, or route interrupts incorrectly across all downstream devices.

## Test/Build Signals
- Validation is mostly indirect through successful build integration and the absence of bring-up regressions on the targeted SH board or controller.
