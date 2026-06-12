# Research: sources/linux/arch/arm/mach-imx/hotplug.c

## Purpose
- This file implements SMP bring-up or CPU hotplug handling for Freescale/NXP i.MX hardware.
- It is responsible for secondary CPU boot vectors, reset sequencing, coherency state, and the hand-off between firmware-visible registers and Linux SMP operations.

## Important APIs/Data Structures
- Key functions include `imx_cpu_die`, `imx_cpu_kill`.

## Control Flow
- The runtime flow centers on `imx_cpu_die` and the registration or callback sites that invoke it from the machine framework.
- Most operations are one-way hardware bring-up or state transitions rather than reusable library-style calls, so ordering is an important part of the design.

## Dependencies
- The file depends on kernel and ARM headers such as <linux/errno.h>, <linux/jiffies.h>, <asm/cacheflush.h>, <asm/cp15.h>, <asm/proc-fns.h>, "common.h", "hardware.h".
- It also depends on sibling i.MX helpers declared in local headers like `common.h`, `hardware.h`, or interrupt/PM support files selected by the machine Makefile.

## Integration Points
- Integration is mostly through callback registration structures and direct calls from neighboring machine files rather than through user-facing driver APIs.

## Risks
- This path touches CPU power, suspend, or secondary-core control; mistakes can manifest as hangs, lost wakeups, or CPUs that never come back online.
- Most logic here is board- or SoC-specific and validated on real hardware, so behavior can be hard to confirm in generic build-only environments.

## Test/Build Signals
- Runtime validation for this file usually comes from booting a Freescale/NXP i.MX machine path and exercising the initialization hook or exported helper it defines.
- Common failure modes are early boot hangs, missing device registration, incorrect interrupt routing, or suspend/SMP regressions rather than unit-test failures.
