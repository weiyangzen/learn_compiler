# Research: sources/linux/arch/sh/boards/board-sh7785lcr.c

## Purpose
Describes the SH7785LCR board with platform devices for heartbeat, NOR flash, USB host, SM501
graphics, and PCA9564-based I2C, while also providing board clock, power-off, and mode-pin
callbacks.

## Important APIs/Data Structures
Important data structures are the NOR flash partition table, the `r8a66597_hcd` platform data, the
SM501 framebuffer and initdata structures, the PCA9564 I2C resources and GPIO lookup table,
`sh7785lcr_devices_setup()`, `sh7785lcr_clk_init()`, `sh7785lcr_power_off()`, and
`sh7785lcr_setup()`.

## Control Flow
A `device_initcall()` registers I2C board info, switches to alternate I2C resources for the
prototype variant when needed, installs the GPIO lookup table, and publishes all platform devices.
Machine setup later programs SM501 DRAM control and installs a custom `pm_power_off` handler, while
separate callbacks set the external clock, IRQ modes, and the board’s mode-pin bitmap.

## Dependencies
Depends on several generic subsystems: flash, USB host, SM501 graphics, I2C PCA platform support,
GPIO descriptor lookups, raw I/O mapping, and SH machine-vector APIs. It also keys off the board
variant helper `mach_is_sh7785lcr_pt()` to choose between two I2C physical mappings.

## Integration Points
Integration is broad for a board file: it feeds generic drivers, shapes shutdown behavior, and
programs a graphics chip’s memory interface during board setup. It is also one of the few board
files here that touches `pm_power_off` directly.

## Risks
Risks include variant-specific resource handling, dependence on successful `ioremap()` during setup
and power-off, and the assumption that the GPIO lookup table matches the real pin controller name.
Because the file glues together unrelated subsystems, partial breakage can surface far from the
original setup code.

## Test/Build Signals
Build signals are the `device_initcall()`, machine vector, and direct use of `pm_power_off`. Runtime
validation is board bring-up, working shutdown, and successful probing of the platform devices.
