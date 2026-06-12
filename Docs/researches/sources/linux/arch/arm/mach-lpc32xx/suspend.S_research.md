# Research: sources/linux/arch/arm/mach-lpc32xx/suspend.S

## Purpose
This assembly file implements low-level `mach-lpc32xx` machine support that cannot be expressed safely in generic C code, typically CPU bring-up, suspend/resume, or fast interrupt entry paths. It is invoked indirectly by higher-level ARM machine code rather than serving as a standalone entry point.

## Important APIs/Data Structures
- Key local interfaces: registration/entry hooks `ENTRY(lpc32xx_sys_suspend)`, `ENTRY(lpc32xx_sys_suspend_sz)`; macros/constants `WORK1_REG`, `WORK2_REG`, `SAVED_HCLK_DIV_REG`, `SAVED_HCLK_PLL_REG`, `SAVED_DRAM_CLKCTRL_REG`, `SAVED_PWR_CTRL_REG`, `CLKPWRBASE_REG`, `EMCBASE_REG`
- External APIs surfaced by includes: `<linux/linkage.h>`, `<asm/assembler.h>`, `"lpc32xx.h"`

## Control Flow
Primary assembly entry labels are `ENTRY(lpc32xx_sys_suspend)`, `ENTRY(lpc32xx_sys_suspend_sz)`.

## Dependencies
Direct dependencies visible in this file include `<linux/linkage.h>`, `<asm/assembler.h>`, `"lpc32xx.h"`. These tie the machine code to ARM arch hooks, OF/device-tree helpers, MMIO accessors, and subsystem-specific helpers.

## Integration Points
It integrates with the ARM machine layer through `ENTRY(lpc32xx_sys_suspend)`, `ENTRY(lpc32xx_sys_suspend_sz)`.

## Risks
This file is high risk because it operates below normal kernel safety nets: calling conventions, cache/TLB state, boot mode assumptions, and exact register sequencing all have to stay aligned with the matching C-side caller and hardware definition.

## Test/Build Signals
- Boot/runtime signal: registration hooks in this file must be reachable during ARM machine discovery or SMP/timer setup
- Validation is mostly boot-path based because these routines are exercised only on the relevant suspend, FIQ, or secondary-startup paths
