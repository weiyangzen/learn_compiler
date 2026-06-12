# Research: sources/linux/arch/arm/mach-mvebu/platsmp-a9.c

## Purpose
This C file implements `mach-mvebu` platform support logic for ARM Linux. It provides machine initialization, SMP, power management, interrupt, timer, or board integration behavior that is selected by configuration and then reached through architecture registration hooks.

## Important APIs/Data Structures
- Key local interfaces: functions `armada_38x_secondary_init()`, `armada_38x_cpu_die()`, `armada_38x_cpu_kill()`; registration/entry hooks `CPU_METHOD_OF_DECLARE(mvebu_armada_375_smp, "marvell,armada-375-smp",`, `CPU_METHOD_OF_DECLARE(mvebu_armada_380_smp, "marvell,armada-380-smp",`, `CPU_METHOD_OF_DECLARE(mvebu_armada_390_smp, "marvell,armada-390-smp",`; data structures `struct task_struct *idle)`
- External APIs surfaced by includes: `<linux/init.h>`, `<linux/io.h>`, `<linux/of.h>`, `<linux/smp.h>`, `<linux/mbus.h>`, `<asm/smp_scu.h>`, `<asm/smp_plat.h>`, `"common.h"`

## Control Flow
The file is reached through architecture hooks such as `CPU_METHOD_OF_DECLARE(mvebu_armada_375_smp, "marvell,armada-375-smp",`, `CPU_METHOD_OF_DECLARE(mvebu_armada_380_smp, "marvell,armada-380-smp",`, `CPU_METHOD_OF_DECLARE(mvebu_armada_390_smp, "marvell,armada-390-smp",`. The main execution path centers on `armada_38x_secondary_init()`, `armada_38x_cpu_die()`, `armada_38x_cpu_kill()`. Most work is one-time machine setup or event-driven callbacks rather than a long-lived algorithmic pipeline.

## Dependencies
Direct dependencies visible in this file include `<linux/init.h>`, `<linux/io.h>`, `<linux/of.h>`, `<linux/smp.h>`, `<linux/mbus.h>`, `<asm/smp_scu.h>`, `<asm/smp_plat.h>`, `"common.h"`, `"pmsu.h"`. These tie the machine code to ARM arch hooks, OF/device-tree helpers, MMIO accessors, and subsystem-specific helpers.

## Integration Points
It integrates with the ARM machine layer through `CPU_METHOD_OF_DECLARE(mvebu_armada_375_smp, "marvell,armada-375-smp",`, `CPU_METHOD_OF_DECLARE(mvebu_armada_380_smp, "marvell,armada-380-smp",`, `CPU_METHOD_OF_DECLARE(mvebu_armada_390_smp, "marvell,armada-390-smp",`.

## Risks
Key risks in this file involve secondary CPU boot ordering and cache coherency assumptions. Bugs here usually show up as early boot hangs, suspend/resume failures, lost interrupts, or hardware blocks that never initialize.

## Test/Build Signals
- Boot/runtime signal: registration hooks in this file must be reachable during ARM machine discovery or SMP/timer setup
- SMP signal: secondary CPU preparation and bring-up should succeed on matching DT compatibles
