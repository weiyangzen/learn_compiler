# Research: sources/linux/arch/arm/mach-mmp/common.c

## Purpose
This C file implements `mach-mmp` platform support logic for ARM Linux. It provides machine initialization, SMP, power management, interrupt, timer, or board integration behavior that is selected by configuration and then reached through architecture registration hooks.

## Important APIs/Data Structures
- Key local interfaces: functions `mmp_map_io()`, `mmp2_map_io()`; macros/constants `MMP_CHIPID`
- External APIs surfaced by includes: `<linux/init.h>`, `<linux/kernel.h>`, `<linux/module.h>`, `<asm/page.h>`, `<asm/mach/map.h>`, `<asm/system_misc.h>`, `"addr-map.h"`, `<linux/soc/mmp/cputype.h>`

## Control Flow
The main execution path centers on `mmp_map_io()`, `mmp2_map_io()`. Most work is one-time machine setup or event-driven callbacks rather than a long-lived algorithmic pipeline.

## Dependencies
Direct dependencies visible in this file include `<linux/init.h>`, `<linux/kernel.h>`, `<linux/module.h>`, `<asm/page.h>`, `<asm/mach/map.h>`, `<asm/system_misc.h>`, `"addr-map.h"`, `<linux/soc/mmp/cputype.h>`, `"common.h"`. These tie the machine code to ARM arch hooks, OF/device-tree helpers, MMIO accessors, and subsystem-specific helpers.

## Integration Points
Neighboring machine files consume helpers such as `mmp_map_io()`, `mmp2_map_io()`.

## Risks
Key risks in this file involve machine-specific MMIO assumptions and device-tree/configuration coupling. Bugs here usually show up as early boot hangs, suspend/resume failures, lost interrupts, or hardware blocks that never initialize.

## Test/Build Signals
- No self-tests are defined in the file; validation depends on successful compile, link, and platform boot behavior on matching hardware
