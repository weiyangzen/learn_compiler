# Research: sources/linux/arch/arm/mach-mediatek/platsmp.c

## Purpose
This C file implements `mach-mediatek` platform support logic for ARM Linux. It provides machine initialization, SMP, power management, interrupt, timer, or board integration behavior that is selected by configuration and then reached through architecture registration hooks.

## Important APIs/Data Structures
- Key local interfaces: functions `mtk_boot_secondary()`, `__mtk_smp_prepare_cpus()`, `mtk_tz_smp_prepare_cpus()`, `mtk_smp_prepare_cpus()`; registration/entry hooks `CPU_METHOD_OF_DECLARE(mt81xx_tz_smp, "mediatek,mt81xx-tz-smp", &mt81xx_tz_smp_ops);`, `CPU_METHOD_OF_DECLARE(mt6589_smp, "mediatek,mt6589-smp", &mt6589_smp_ops);`; data structures `struct mtk_smp_boot_info {`; macros/constants `MTK_MAX_CPU`, `MTK_SMP_REG_SIZE`
- External APIs surfaced by includes: `<linux/io.h>`, `<linux/memblock.h>`, `<linux/of.h>`, `<linux/of_address.h>`, `<linux/string.h>`, `<linux/threads.h>`

## Control Flow
The file is reached through architecture hooks such as `CPU_METHOD_OF_DECLARE(mt81xx_tz_smp, "mediatek,mt81xx-tz-smp", &mt81xx_tz_smp_ops);`, `CPU_METHOD_OF_DECLARE(mt6589_smp, "mediatek,mt6589-smp", &mt6589_smp_ops);`. The main execution path centers on `mtk_boot_secondary()`, `__mtk_smp_prepare_cpus()`, `mtk_tz_smp_prepare_cpus()`, `mtk_smp_prepare_cpus()`. Most work is one-time machine setup or event-driven callbacks rather than a long-lived algorithmic pipeline.

## Dependencies
Direct dependencies visible in this file include `<linux/io.h>`, `<linux/memblock.h>`, `<linux/of.h>`, `<linux/of_address.h>`, `<linux/string.h>`, `<linux/threads.h>`. These tie the machine code to ARM arch hooks, OF/device-tree helpers, MMIO accessors, and subsystem-specific helpers.

## Integration Points
It integrates with the ARM machine layer through `CPU_METHOD_OF_DECLARE(mt81xx_tz_smp, "mediatek,mt81xx-tz-smp", &mt81xx_tz_smp_ops);`, `CPU_METHOD_OF_DECLARE(mt6589_smp, "mediatek,mt6589-smp", &mt6589_smp_ops);`.

## Risks
Key risks in this file involve secondary CPU boot ordering and cache coherency assumptions. Bugs here usually show up as early boot hangs, suspend/resume failures, lost interrupts, or hardware blocks that never initialize.

## Test/Build Signals
- Boot/runtime signal: registration hooks in this file must be reachable during ARM machine discovery or SMP/timer setup
- SMP signal: secondary CPU preparation and bring-up should succeed on matching DT compatibles
