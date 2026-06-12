# Research: sources/linux/arch/sh/boards/mach-hp6xx/pm.c

## Purpose
This file provides board-specific suspend entry support. It complements the generic SH power-management code with hardware sequencing needed to enter low-power state and return safely on this handheld platform.

## Important APIs/data structures
Key functions include `pm_enter`, `hp6x0_pm_enter`. Notable kernel-facing APIs used here are `suspend_set_ops`.

## Control flow
The core path remains dormant until power-management code calls into it. At that point it snapshots status, programs board registers for suspend or power reporting, and hands control back to generic SH or APM infrastructure.

## Dependencies
Key header dependencies are `linux/init.h`, `linux/suspend.h`, `linux/errno.h`, `linux/time.h`, `linux/delay.h`, `linux/gfp.h`, `asm/io.h`, `asm/hd64461.h`, .... It also depends on kernel services reached through `suspend_set_ops`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: Initcall entry points include `hp6x0_pm_init`; power-management hookup uses `suspend_set_ops`.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. Power-management and special-memory helpers are harder to test on non-target hardware, so regressions can survive until real-board validation.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: boot should reach init hooks such as `hp6x0_pm_init`; suspend/resume should complete with the board hooks active.
