# Research: sources/linux/arch/arm/mach-mv78xx0/irq.c

## Purpose
This C file implements `mach-mv78xx0` platform support logic for ARM Linux. It provides machine initialization, SMP, power management, interrupt, timer, or board integration behavior that is selected by configuration and then reached through architecture registration hooks.

## Important APIs/Data Structures
- Key local interfaces: functions `mv78xx0_legacy_handle_irq()`, `mv78xx0_init_irq()`
- External APIs surfaced by includes: `<linux/gpio.h>`, `<linux/kernel.h>`, `<linux/irq.h>`, `<linux/io.h>`, `<asm/exception.h>`, `<plat/orion-gpio.h>`, `<plat/irq.h>`, `"bridge-regs.h"`

## Control Flow
The main execution path centers on `mv78xx0_legacy_handle_irq()`, `mv78xx0_init_irq()`. Most work is one-time machine setup or event-driven callbacks rather than a long-lived algorithmic pipeline.

## Dependencies
Direct dependencies visible in this file include `<linux/gpio.h>`, `<linux/kernel.h>`, `<linux/irq.h>`, `<linux/io.h>`, `<asm/exception.h>`, `<plat/orion-gpio.h>`, `<plat/irq.h>`, `"bridge-regs.h"`, `"common.h"`. These tie the machine code to ARM arch hooks, OF/device-tree helpers, MMIO accessors, and subsystem-specific helpers.

## Integration Points
Neighboring machine files consume helpers such as `mv78xx0_legacy_handle_irq()`, `mv78xx0_init_irq()`.

## Risks
Key risks in this file involve interrupt acknowledgment, masking, and reentrancy. Bugs here usually show up as early boot hangs, suspend/resume failures, lost interrupts, or hardware blocks that never initialize.

## Test/Build Signals
- No self-tests are defined in the file; validation depends on successful compile, link, and platform boot behavior on matching hardware
