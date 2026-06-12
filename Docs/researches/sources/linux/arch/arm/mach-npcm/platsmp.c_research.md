# Research: sources/linux/arch/arm/mach-npcm/platsmp.c

## Purpose
This C file implements `mach-npcm` platform support logic for ARM Linux. It provides machine initialization, SMP, power management, interrupt, timer, or board integration behavior that is selected by configuration and then reached through architecture registration hooks.

## Important APIs/Data Structures
- Key local interfaces: functions `npcm7xx_smp_prepare_cpus()`; registration/entry hooks `CPU_METHOD_OF_DECLARE(npcm7xx_smp, "nuvoton,npcm750-smp", &npcm7xx_smp_ops);`; data structures `struct task_struct *idle)`, `struct device_node *gcr_np;`, `struct device_node *scu_np;`; macros/constants `pr_fmt(fmt)`, `NPCM7XX_SCRPAD_REG`
- External APIs surfaced by includes: `<linux/delay.h>`, `<linux/smp.h>`, `<linux/io.h>`, `<linux/of.h>`, `<linux/of_address.h>`, `<asm/cacheflush.h>`, `<asm/smp.h>`, `<asm/smp_plat.h>`

## Control Flow
The file is reached through architecture hooks such as `CPU_METHOD_OF_DECLARE(npcm7xx_smp, "nuvoton,npcm750-smp", &npcm7xx_smp_ops);`. The main execution path centers on `npcm7xx_smp_prepare_cpus()`. Most work is one-time machine setup or event-driven callbacks rather than a long-lived algorithmic pipeline.

## Dependencies
Direct dependencies visible in this file include `<linux/delay.h>`, `<linux/smp.h>`, `<linux/io.h>`, `<linux/of.h>`, `<linux/of_address.h>`, `<asm/cacheflush.h>`, `<asm/smp.h>`, `<asm/smp_plat.h>`, `<asm/smp_scu.h>`. These tie the machine code to ARM arch hooks, OF/device-tree helpers, MMIO accessors, and subsystem-specific helpers.

## Integration Points
It integrates with the ARM machine layer through `CPU_METHOD_OF_DECLARE(npcm7xx_smp, "nuvoton,npcm750-smp", &npcm7xx_smp_ops);`.

## Risks
Key risks in this file involve secondary CPU boot ordering and cache coherency assumptions. Bugs here usually show up as early boot hangs, suspend/resume failures, lost interrupts, or hardware blocks that never initialize.

## Test/Build Signals
- Boot/runtime signal: registration hooks in this file must be reachable during ARM machine discovery or SMP/timer setup
- SMP signal: secondary CPU preparation and bring-up should succeed on matching DT compatibles
