# Research: sources/linux/arch/arm/mach-omap2/ti81xx-restart.c

## Purpose
Minimal restart hook for TI81xx parts. It asserts the cold-reset bit in the PRM reset-control register and then spins forever, relying on hardware reset to terminate execution.

## Important APIs/Data Structures
Notable callable symbols: `ti81xx_restart`.
Notable constants/macros: `TI81XX_PRM_DEVICE_RSTCTRL`, `TI81XX_GLOBAL_RST_COLD`.

## Control Flow
Notable entry points in file order are `ti81xx_restart`. That sequence is the best shorthand for the local control flow in this compilation unit.

## Dependencies
Direct include dependencies: `linux/kernel.h`, `linux/init.h`, `linux/reboot.h`, `iomap.h`, `common.h`, `control.h`, `prm3xxx.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports.

## Risks
Contains an intentional infinite loop after asserting reset, so failed reset hardware would hang the cpu.

## Test/Build Signals
## Test/build signals
no dedicated self-test hooks are present; validation is mostly build coverage plus boot-time exercise on matching hardware.
