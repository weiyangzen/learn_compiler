# Research: sources/linux/arch/arm/mach-davinci/common.c

## Purpose
This file exists to code commons to all DaVinci SoCs; 2009 (c) MontaVista Software, Inc.

## Important APIs/Data Structures
Primary routines: `davinci_init_id`, `davinci_common_init`, `davinci_init_late`.
Named data structures: `davinci_soc_info`, `davinci_id`.

## Control Flow
Execution centers on routines such as `davinci_init_id`, `davinci_common_init`, `davinci_init_late`. Ordering is driven by generic ARM init callbacks, board init, or subsystem registration rather than by a standalone loop.

## Dependencies
Direct code dependencies: `linux/module.h`, `linux/io.h`, `linux/etherdevice.h`, `linux/davinci_emac.h`, `linux/dma-mapping.h`, `linux/platform_data/davinci-cpufreq.h`, `asm/tlb.h`, `asm/mach/map.h`, `common.h`, `cputype.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-davinci` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `davinci_init_id`, `davinci_common_init`, `davinci_init_late` when those symbols are referenced from other files or callback tables.

## Risks
- Register offsets and MMIO sequencing must stay aligned with the hardware manual; mistakes usually fail at boot time and are difficult to debug.

## Test/Build Signals
Runtime signal: most of this code executes during early boot or board bring-up, so validation usually comes from successful kernel start-up on matching hardware or DTs.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
