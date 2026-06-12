# Research: sources/linux/arch/arm/mach-dove/mpp.c

## Purpose
This source file configures SoC pin multiplexing or MPP state for `mach-dove`.

## Important APIs/Data Structures
Primary routines: `dove_mpp_gpio_mode`, `dove_mpp_dump_regs`, `dove_mpp_cfg_nfc`, `dove_mpp_cfg_au1`, `dove_mpp_conf_grp`.
Named data structures: `dove_mpp_grp`.

## Control Flow
Callers pass symbolic pin or group selections, and this file translates them into register/bitfield updates that activate the requested hardware function.

## Dependencies
Direct code dependencies: `linux/kernel.h`, `linux/gpio.h`, `linux/io.h`, `plat/mpp.h`, `plat/orion-gpio.h`, `dove.h`, `mpp.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-dove` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `dove_mpp_gpio_mode`, `dove_mpp_dump_regs`, `dove_mpp_cfg_nfc`, `dove_mpp_cfg_au1`, `dove_mpp_conf_grp` when those symbols are referenced from other files or callback tables.

## Risks
- Register offsets and MMIO sequencing must stay aligned with the hardware manual; mistakes usually fail at boot time and are difficult to debug.

## Test/Build Signals
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
