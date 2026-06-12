# Research: sources/linux/arch/arm/mach-mvebu/board-v7.c

## Purpose
This C file implements `mach-mvebu` platform support logic for ARM Linux. It provides machine initialization, SMP, power management, interrupt, timer, or board integration behavior that is selected by configuration and then reached through architecture registration hooks.

## Important APIs/Data Structures
- Key local interfaces: functions `mvebu_scu_enable()`, `mvebu_memblock_reserve()`, `mvebu_init_irq()`, `i2c_quirk()`, `for_each_compatible_node()`, `mvebu_dt_init()`, `armada_370_xp_dt_fixup()`, `DT_MACHINE_START()`; registration/entry hooks `DT_MACHINE_START(ARMADA_370_XP_DT, "Marvell Armada 370/XP (Device Tree)")`, `DT_MACHINE_START(ARMADA_375_DT, "Marvell Armada 375 (Device Tree)")`, `DT_MACHINE_START(ARMADA_38X_DT, "Marvell Armada 380/385 (Device Tree)")`, `DT_MACHINE_START(ARMADA_39X_DT, "Marvell Armada 39x (Device Tree)")`; data structures `struct device_node *np =`, `struct device_node *np;`, `struct property *new_compat;`; macros/constants `MVEBU_DDR_TRAINING_AREA_SZ`
- External APIs surfaced by includes: `<linux/kernel.h>`, `<linux/init.h>`, `<linux/of_address.h>`, `<linux/of_fdt.h>`, `<linux/io.h>`, `<linux/clocksource.h>`, `<linux/dma-mapping.h>`, `<linux/memblock.h>`

## Control Flow
The file is reached through architecture hooks such as `DT_MACHINE_START(ARMADA_370_XP_DT, "Marvell Armada 370/XP (Device Tree)")`, `DT_MACHINE_START(ARMADA_375_DT, "Marvell Armada 375 (Device Tree)")`, `DT_MACHINE_START(ARMADA_38X_DT, "Marvell Armada 380/385 (Device Tree)")`, `DT_MACHINE_START(ARMADA_39X_DT, "Marvell Armada 39x (Device Tree)")`. The main execution path centers on `mvebu_scu_enable()`, `mvebu_memblock_reserve()`, `mvebu_init_irq()`, `i2c_quirk()`, `for_each_compatible_node()`, `mvebu_dt_init()`. Most work is one-time machine setup or event-driven callbacks rather than a long-lived algorithmic pipeline.

## Dependencies
Direct dependencies visible in this file include `<linux/kernel.h>`, `<linux/init.h>`, `<linux/of_address.h>`, `<linux/of_fdt.h>`, `<linux/io.h>`, `<linux/clocksource.h>`, `<linux/dma-mapping.h>`, `<linux/memblock.h>`, `<linux/mbus.h>`, `<linux/slab.h>`. These tie the machine code to ARM arch hooks, OF/device-tree helpers, MMIO accessors, and subsystem-specific helpers.

## Integration Points
It integrates with the ARM machine layer through `DT_MACHINE_START(ARMADA_370_XP_DT, "Marvell Armada 370/XP (Device Tree)")`, `DT_MACHINE_START(ARMADA_375_DT, "Marvell Armada 375 (Device Tree)")`, `DT_MACHINE_START(ARMADA_38X_DT, "Marvell Armada 380/385 (Device Tree)")`, `DT_MACHINE_START(ARMADA_39X_DT, "Marvell Armada 39x (Device Tree)")`.

## Risks
Key risks in this file involve machine-specific MMIO assumptions and device-tree/configuration coupling. Bugs here usually show up as early boot hangs, suspend/resume failures, lost interrupts, or hardware blocks that never initialize.

## Test/Build Signals
- Boot/runtime signal: registration hooks in this file must be reachable during ARM machine discovery or SMP/timer setup
