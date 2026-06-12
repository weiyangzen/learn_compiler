# Research: sources/linux/arch/arm/mach-mvebu/kirkwood-pm.c

## Purpose
This C file implements `mach-mvebu` platform support logic for ARM Linux. It provides machine initialization, SMP, power management, interrupt, timer, or board integration behavior that is selected by configuration and then reached through architecture registration hooks.

## Important APIs/Data Structures
- Key local interfaces: functions `kirkwood_low_power()`, `kirkwood_suspend_enter()`, `kirkwood_pm_valid_standby()`, `kirkwood_pm_init()`
- External APIs surfaced by includes: `<linux/kernel.h>`, `<linux/suspend.h>`, `<linux/io.h>`, `"kirkwood.h"`, `"kirkwood-pm.h"`

## Control Flow
The main execution path centers on `kirkwood_low_power()`, `kirkwood_suspend_enter()`, `kirkwood_pm_valid_standby()`, `kirkwood_pm_init()`. Most work is one-time machine setup or event-driven callbacks rather than a long-lived algorithmic pipeline.

## Dependencies
Direct dependencies visible in this file include `<linux/kernel.h>`, `<linux/suspend.h>`, `<linux/io.h>`, `"kirkwood.h"`, `"kirkwood-pm.h"`. These tie the machine code to ARM arch hooks, OF/device-tree helpers, MMIO accessors, and subsystem-specific helpers.

## Integration Points
Neighboring machine files consume helpers such as `kirkwood_low_power()`, `kirkwood_suspend_enter()`, `kirkwood_pm_valid_standby()`, `kirkwood_pm_init()`.

## Risks
Key risks in this file involve power-state sequencing and resume assumptions. Bugs here usually show up as early boot hangs, suspend/resume failures, lost interrupts, or hardware blocks that never initialize.

## Test/Build Signals
- No self-tests are defined in the file; validation depends on successful compile, link, and platform boot behavior on matching hardware
