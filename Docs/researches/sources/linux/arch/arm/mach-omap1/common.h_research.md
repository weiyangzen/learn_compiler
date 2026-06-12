# Research: sources/linux/arch/arm/mach-omap1/common.h

## Purpose
Shared OMAP1 machine header that declares the common boot hooks, reset/timer helpers, NAND command handler, optional serial-wakeup and 32K-timer hooks, and a few architecture-specific utility entry points.

## Important APIs/Data Structures
- Machine lifecycle hooks: `omap1_map_io()`, `omap1_init_early()`, `omap1_init_irq()`, `omap1_init_late()`, `omap1_timer_init()`, and `omap1_restart()`.
- Optional helper declarations like `omap_serial_wakeup_init()`, `omap_32k_timer_init()`, and `ocpi_enable()`.
- `omap1_handle_irq()` declaration ties the header into the interrupt implementation in `irq.c`.

## Control Flow
- No runtime implementation here; the header defines the canonical sequencing contract used by each `MACHINE_START()` block in board files.

## Dependencies
- Includes `irqs.h`, `soc.h`, and `i2c.h` so board files using this header inherit the shared OMAP1 interrupt and bus interfaces.
- Pulls in reboot and exception interfaces from the generic kernel/ARM layers.

## Integration Points
- Board files in this subset consistently reference these declarations in their `MACHINE_START()` descriptors.
- `devices.c`, `io.c`, `irq.c`, and `id.c` provide many of the concrete functions declared here.

## Risks
- Because this is a central contract header, declaration drift would cause wide compile failures or, worse, incorrect machine-descriptor wiring.
- Optional stubbed helpers can hide missing feature support at runtime; a board may build cleanly while a feature simply becomes a no-op.

## Test/Build Signals
- Build signal is successful compilation of board files and core OMAP1 support with consistent prototypes.
- Runtime signal is correct machine-boot sequencing through the declared init hooks.
