# Research: sources/linux/arch/arm/mach-davinci/sleep.S

## Purpose
This assembly file implements low-level routines such as `davinci_cpu_suspend`, `davinci_ddr_psc_config`, `davinci_cpu_suspend_sz` for CPU bring-up, suspend/resume, or firmware handoff.

## Important APIs/Data Structures
Primary routines: `ENTRY`, `ENDPROC`.
Notable constants/macros: `BIT`, `PHYRDY_CYCLES`, `PLL_BYPASS_CYCLES`, `PLL_RESET_CYCLES`, `PLL_LOCK_CYCLES`, `DEEPSLEEP_SLEEPENABLE_BIT`.
Assembly entry points: `davinci_cpu_suspend`, `davinci_ddr_psc_config`, `davinci_cpu_suspend_sz`.

## Control Flow
Control flow is entry-point driven: execution reaches `davinci_cpu_suspend`, `davinci_ddr_psc_config`, `davinci_cpu_suspend_sz` from early boot, secondary CPU release, or suspend/resume trampolines, performs register-level setup, and then returns to higher-level ARM code.

## Dependencies
Direct code dependencies: `linux/linkage.h`, `asm/assembler.h`, `psc.h`, `ddr2.h`, `clock.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-davinci` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `ENTRY`, `ENDPROC` when those symbols are referenced from other files or callback tables.
Assembly entry points connect directly to generic ARM boot or suspend trampolines.

## Risks
- Suspend paths are brittle because resume requires exact save/restore ordering across PMU, cache, firmware, and wake-up state.

## Test/Build Signals
Runtime signal: suspend/resume coverage requires exercising platform low-power states, not just a successful compile.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
