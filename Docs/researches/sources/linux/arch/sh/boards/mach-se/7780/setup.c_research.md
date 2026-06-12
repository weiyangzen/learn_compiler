# Research: sources/linux/arch/sh/boards/mach-se/7780/setup.c

## Purpose
Board-support source for the SolutionEngine family at `sources/linux/arch/sh/boards/mach-se/7780/setup.c`. It wires platform devices, IRQ routing, or board-specific initialization for a concrete SH reference board.

## Important APIs/Data Structures
- Functions or entry points: `se7780_devices_setup`, `se7780_setup`.
- Data structures: `resource`, `platform_device`, `sh_machine_vector`.
- Key macros or constants: `GPIO_PHCR`, `GPIO_PMSELR`, `GPIO_PECR`.

## Control Flow
Initialization is anchored by initcall hooks such as `se7780_devices_setup`. Within the file, the main callable steps revolve around `se7780_devices_setup`, `se7780_setup`, with early setup registering devices, IRQ paths, or helper tables before generic subsystems probe.

## Dependencies
- Included headers: `<linux/init.h>`, `<linux/platform_device.h>`, `<asm/machvec.h>`, `<mach-se/mach/se7780.h>`, `<asm/io.h>`, `<asm/heartbeat.h>`.
- Observed subsystem dependencies: `MMIO register access`, `IRQ core APIs`, `DMA subsystem types`, `PCI core structures`, `GPIO and irqdomain helpers`, `platform-device registration`.

## Integration Points
- Integrates the SolutionEngine 7780 board build with its `setup.c` and `irq.c` support files.
- Call-level integration is visible through symbols such as `se7780_devices_setup`, `se7780_setup`.

## Risks
- Direct register programming makes ordering, address constants, and bit definitions critical; a single wrong value can break board bring-up or hang the bus.
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.
- DMA paths are concurrency-sensitive: stale residue tracking, ownership bugs, or bad address programming can corrupt memory outside the requesting device.
- PCI controller mistakes can mis-size resources, corrupt config-space access, or route interrupts incorrectly across all downstream devices.

## Test/Build Signals
- Initcall presence (`se7780_devices_setup`) means boot logs and successful subsystem registration are the first runtime checks.
- The source emits `printk`/`pr_*` diagnostics, so boot logs can confirm whether its setup path ran and whether controller state looked sane.
