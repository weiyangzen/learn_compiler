# Research: sources/linux/arch/arm/mach-mvebu/platsmp.c

## Purpose
This C file implements `mach-mvebu` platform support logic for ARM Linux. It provides machine initialization, SMP, power management, interrupt, timer, or board integration behavior that is selected by configuration and then reached through architecture registration hooks.

## Important APIs/Data Structures
- Key local interfaces: functions `armada_xp_boot_secondary()`, `armada_xp_secondary_init()`, `armada_xp_smp_init_cpus()`, `armada_xp_sync_secondary_clk()`, `armada_xp_smp_prepare_cpus()`, `resource_size()`, `armada_xp_cpu_die()`, `armada_xp_cpu_kill()`; registration/entry hooks `CPU_METHOD_OF_DECLARE(armada_xp_smp, "marvell,armada-xp-smp",`, `CPU_METHOD_OF_DECLARE(mv98dx3236_smp, "marvell,98dx3236-smp",`; data structures `struct clk *cpu_clk;`, `struct device_node *np = of_get_cpu_node(cpu, NULL);`, `struct clk *cpu_clk = get_cpu_clk(cpu);`, `struct device_node *node;`, `struct resource res;`; macros/constants `ARMADA_XP_MAX_CPUS`, `AXP_BOOTROM_BASE`, `AXP_BOOTROM_SIZE`, `MV98DX3236_CPU_RESUME_CTRL_REG`, `MV98DX3236_CPU_RESUME_ADDR_REG`
- External APIs surfaced by includes: `<linux/init.h>`, `<linux/smp.h>`, `<linux/clk.h>`, `<linux/of.h>`, `<linux/of_address.h>`, `<linux/mbus.h>`, `<asm/cacheflush.h>`, `<asm/smp_plat.h>`

## Control Flow
The file is reached through architecture hooks such as `CPU_METHOD_OF_DECLARE(armada_xp_smp, "marvell,armada-xp-smp",`, `CPU_METHOD_OF_DECLARE(mv98dx3236_smp, "marvell,98dx3236-smp",`. The main execution path centers on `armada_xp_boot_secondary()`, `armada_xp_secondary_init()`, `armada_xp_smp_init_cpus()`, `armada_xp_sync_secondary_clk()`, `armada_xp_smp_prepare_cpus()`, `resource_size()`. Most work is one-time machine setup or event-driven callbacks rather than a long-lived algorithmic pipeline.

## Dependencies
Direct dependencies visible in this file include `<linux/init.h>`, `<linux/smp.h>`, `<linux/clk.h>`, `<linux/of.h>`, `<linux/of_address.h>`, `<linux/mbus.h>`, `<asm/cacheflush.h>`, `<asm/smp_plat.h>`, `"common.h"`, `"armada-370-xp.h"`. These tie the machine code to ARM arch hooks, OF/device-tree helpers, MMIO accessors, and subsystem-specific helpers.

## Integration Points
It integrates with the ARM machine layer through `CPU_METHOD_OF_DECLARE(armada_xp_smp, "marvell,armada-xp-smp",`, `CPU_METHOD_OF_DECLARE(mv98dx3236_smp, "marvell,98dx3236-smp",`.

## Risks
Key risks in this file involve secondary CPU boot ordering and cache coherency assumptions. Bugs here usually show up as early boot hangs, suspend/resume failures, lost interrupts, or hardware blocks that never initialize.

## Test/Build Signals
- Boot/runtime signal: registration hooks in this file must be reachable during ARM machine discovery or SMP/timer setup
- SMP signal: secondary CPU preparation and bring-up should succeed on matching DT compatibles
