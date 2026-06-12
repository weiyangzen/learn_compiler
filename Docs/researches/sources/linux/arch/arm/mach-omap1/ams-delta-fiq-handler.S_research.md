# Research: sources/linux/arch/arm/mach-omap1/ams-delta-fiq-handler.S

## Purpose
This assembly file implements low-level `mach-omap1` machine support that cannot be expressed safely in generic C code, typically CPU bring-up, suspend/resume, or fast interrupt entry paths. It is invoked indirectly by higher-level ARM machine code rather than serving as a standalone entry point.

## Important APIs/Data Structures
- Key local interfaces: registration/entry hooks `ENTRY(qwerty_fiqin_start)`; macros/constants `OMAP1510_GPIO_BASE`, `KEYBRD_DATA_MASK`, `KEYBRD_CLK_MASK`, `MODEM_IRQ_MASK`, `HOOK_SWITCH_MASK`, `OTHERS_MASK`, `DEFERRED_FIQ_MASK`, `GPIO_BANK1_MASK`
- External APIs surfaced by includes: `<linux/linkage.h>`, `<linux/platform_data/ams-delta-fiq.h>`, `<linux/platform_data/gpio-omap.h>`, `<linux/soc/ti/omap1-io.h>`, `<asm/assembler.h>`, `<asm/irq.h>`, `"hardware.h"`, `"ams-delta-fiq.h"`

## Control Flow
Primary assembly entry labels are `ENTRY(qwerty_fiqin_start)`.

## Dependencies
Direct dependencies visible in this file include `<linux/linkage.h>`, `<linux/platform_data/ams-delta-fiq.h>`, `<linux/platform_data/gpio-omap.h>`, `<linux/soc/ti/omap1-io.h>`, `<asm/assembler.h>`, `<asm/irq.h>`, `"hardware.h"`, `"ams-delta-fiq.h"`, `"board-ams-delta.h"`, `"iomap.h"`. These tie the machine code to ARM arch hooks, OF/device-tree helpers, MMIO accessors, and subsystem-specific helpers.

## Integration Points
It integrates with the ARM machine layer through `ENTRY(qwerty_fiqin_start)`.

## Risks
This file is high risk because it operates below normal kernel safety nets: calling conventions, cache/TLB state, boot mode assumptions, and exact register sequencing all have to stay aligned with the matching C-side caller and hardware definition.

## Test/Build Signals
- Boot/runtime signal: registration hooks in this file must be reachable during ARM machine discovery or SMP/timer setup
- Validation is mostly boot-path based because these routines are exercised only on the relevant suspend, FIQ, or secondary-startup paths
