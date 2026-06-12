# Research: sources/linux/arch/arm/mach-orion5x/board-dt.c

## Purpose
Generic Orion5x flattened-device-tree machine descriptor. It combines common SoC initialization with DT population, board-specific DT hooks, and auxdata mappings for legacy platform-driver names.

## Important APIs/Data Structures
Notable callable symbols: `orion5x_dt_init`, `orion5x_id`, `printk`, `BUG_ON`, `orion5x_setup_wins`, `cpu_idle_poll_ctrl`, `mss2_init`, `d2net_init`.
Notable structs/types: `of_dev_auxdata`.

## Control Flow
`DT_MACHINE_START()` points at `orion5x_dt_init()`. That function prints the detected SoC ID, initializes MBUS from DT, replays the common address-window setup, applies the 5281-D0 WFI workaround when needed, triggers optional board-specific DT hooks such as `mss2_init()`/`d2net_init()`, and finally populates platform devices from the device tree using the auxdata table.

## Dependencies
Direct include dependencies: `linux/kernel.h`, `linux/init.h`, `linux/of.h`, `linux/of_platform.h`, `linux/cpu.h`, `linux/mbus.h`, `linux/clocksource.h`, `asm/system_misc.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports. Most visible integration points are `MACHINE_START`, `DT_MACHINE_START`, `of_platform_default_populate`.

## Risks
No special algorithmic risk stands out, but this machine-layer code still has high blast radius because it runs during boot and hardware bring-up.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`); provides an ARM machine descriptor.
