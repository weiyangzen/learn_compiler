# Research: sources/linux/arch/arm/mach-mstar/mstarv7.c

## Purpose
This C file implements `mach-mstar` platform support logic for ARM Linux. It provides machine initialization, SMP, power management, interrupt, timer, or board integration behavior that is selected by configuration and then reached through architecture registration hooks.

## Important APIs/Data Structures
- Key local interfaces: functions `mstarv7_mb()`, `mstarv7_boot_secondary()`, `mstarv7_init()`, `DT_MACHINE_START()`; registration/entry hooks `DT_MACHINE_START(MSTARV7_DT, "MStar/Sigmastar Armv7 (Device Tree)")`; data structures `struct device_node *np;`, `struct device_node *np;`; macros/constants `MSTARV7_L3BRIDGE_FLUSH`, `MSTARV7_L3BRIDGE_STATUS`, `MSTARV7_L3BRIDGE_FLUSH_TRIGGER`, `MSTARV7_L3BRIDGE_STATUS_DONE`, `MSTARV7_CPU1_BOOT_ADDR_HIGH`, `MSTARV7_CPU1_BOOT_ADDR_LOW`, `MSTARV7_CPU1_UNLOCK`, `MSTARV7_CPU1_UNLOCK_MAGIC`
- External APIs surfaced by includes: `<linux/init.h>`, `<asm/mach/arch.h>`, `<asm/mach/map.h>`, `<linux/of.h>`, `<linux/of_address.h>`, `<linux/io.h>`

## Control Flow
The file is reached through architecture hooks such as `DT_MACHINE_START(MSTARV7_DT, "MStar/Sigmastar Armv7 (Device Tree)")`. The main execution path centers on `mstarv7_mb()`, `mstarv7_boot_secondary()`, `mstarv7_init()`, `DT_MACHINE_START()`. Most work is one-time machine setup or event-driven callbacks rather than a long-lived algorithmic pipeline.

## Dependencies
Direct dependencies visible in this file include `<linux/init.h>`, `<asm/mach/arch.h>`, `<asm/mach/map.h>`, `<linux/of.h>`, `<linux/of_address.h>`, `<linux/io.h>`. These tie the machine code to ARM arch hooks, OF/device-tree helpers, MMIO accessors, and subsystem-specific helpers.

## Integration Points
It integrates with the ARM machine layer through `DT_MACHINE_START(MSTARV7_DT, "MStar/Sigmastar Armv7 (Device Tree)")`.

## Risks
Key risks in this file involve machine-specific MMIO assumptions and device-tree/configuration coupling. Bugs here usually show up as early boot hangs, suspend/resume failures, lost interrupts, or hardware blocks that never initialize.

## Test/Build Signals
- Boot/runtime signal: registration hooks in this file must be reachable during ARM machine discovery or SMP/timer setup
