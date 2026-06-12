# Research: sources/linux/arch/arm/mach-davinci/pm.c

## Purpose
This source file implements power-management flow for `mach-davinci`, including suspend/resume preparation, low-power entry, or firmware-mediated transitions.

## Important APIs/Data Structures
Primary routines: `davinci_sram_push`, `davinci_pm_suspend`, `davinci_pm_enter`, `davinci_pm_init`.
Notable constants/macros: `DA850_PLL1_BASE`, `DEEPSLEEP_SLEEPCOUNT_MASK`, `DEEPSLEEP_SLEEPCOUNT`.

## Control Flow
The main flow gathers suspend context, programs PMU/clock/DDR state, enters a low-power primitive or secure firmware call, and restores boot vectors, cache state, and wake masks on resume.

## Dependencies
Direct code dependencies: `linux/pm.h`, `linux/suspend.h`, `linux/module.h`, `linux/platform_device.h`, `linux/clk.h`, `linux/spinlock.h`, `asm/cacheflush.h`, `asm/delay.h`, `asm/io.h`, `common.h`, `da8xx.h`, `mux.h`, and 4 more..
The file also depends on generic ARM machine infrastructure and sibling `mach-davinci` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `davinci_sram_push`, `davinci_pm_suspend`, `davinci_pm_enter`, `davinci_pm_init` when those symbols are referenced from other files or callback tables.

## Risks
- Register offsets and MMIO sequencing must stay aligned with the hardware manual; mistakes usually fail at boot time and are difficult to debug.
- Suspend paths are brittle because resume requires exact save/restore ordering across PMU, cache, firmware, and wake-up state.

## Test/Build Signals
Runtime signal: suspend/resume coverage requires exercising platform low-power states, not just a successful compile.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
