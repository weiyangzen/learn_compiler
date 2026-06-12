# Research: sources/linux/arch/sh/boards/mach-hp6xx/hp6xx_apm.c

## Purpose
This file bridges board battery and AC state into the legacy APM emulation layer. It exists so older userspace can still query power status and receive wakeup notifications on this platform.

## Important APIs/data structures
Key functions include `hp6x0_apm_get_power_status`, `hp6x0_apm_interrupt`. Notable kernel-facing APIs used here are `module_init`, `module_exit`, `request_irq`.

## Control flow
The core path remains dormant until power-management code calls into it. At that point it snapshots status, programs board registers for suspend or power reporting, and hands control back to generic SH or APM infrastructure.

## Dependencies
Key header dependencies are `linux/module.h`, `linux/kernel.h`, `linux/init.h`, `linux/interrupt.h`, `linux/apm-emulation.h`, `linux/io.h`, `asm/adc.h`, `mach/hp6xx.h`. It also depends on kernel services reached through `module_init`, `module_exit`, `request_irq`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: module-style entry uses `module_init`/`module_exit`.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. Power-management and special-memory helpers are harder to test on non-target hardware, so regressions can survive until real-board validation.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: module insertion and ioctl or char-device behavior should work at runtime.
