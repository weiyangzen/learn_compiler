# Research: sources/linux/arch/arm/mach-imx/pm-imx7ulp.c

## Purpose
- This file implements low-level power-management or system-control logic for Freescale/NXP i.MX platforms.
- It coordinates the hardware blocks that gate clocks, memory, interrupts, reset, or CPU power states during idle, suspend, restart, or hotplug sequences.

## Important APIs/Data Structures
- Key functions include `imx7ulp_set_lpm`, `imx7ulp_pm_init`.
- Important local data definitions include `ulp_cpu_pwr_mode`, `device_node`, `SMC_PMCTRL`, `BP_PMCTRL_PSTOPO`, `PSTOPO_PSTOP3`, `PSTOPO_PSTOP2`, `PSTOPO_PSTOP1`, `BP_PMCTRL_RUNM`, `RUNM_RUN`, `BP_PMCTRL_STOPM`.

## Control Flow
- The runtime flow centers on `imx7ulp_set_lpm` and the registration or callback sites that invoke it from the machine framework.
- Most operations are one-way hardware bring-up or state transitions rather than reusable library-style calls, so ordering is an important part of the design.

## Dependencies
- The file depends on kernel and ARM headers such as <linux/io.h>, <linux/of.h>, <linux/of_address.h>, "common.h".
- It also depends on sibling i.MX helpers declared in local headers like `common.h`, `hardware.h`, or interrupt/PM support files selected by the machine Makefile.

## Integration Points
- Integration is mostly through callback registration structures and direct calls from neighboring machine files rather than through user-facing driver APIs.

## Risks
- The code directly programs MMIO or port-mapped registers, so ordering mistakes, bad offsets, or wrong compatible matches can cause early-boot failures that are difficult to diagnose.
- This path touches CPU power, suspend, or secondary-core control; mistakes can manifest as hangs, lost wakeups, or CPUs that never come back online.
- Most logic here is board- or SoC-specific and validated on real hardware, so behavior can be hard to confirm in generic build-only environments.

## Test/Build Signals
- Runtime validation for this file usually comes from booting a Freescale/NXP i.MX machine path and exercising the initialization hook or exported helper it defines.
- Common failure modes are early boot hangs, missing device registration, incorrect interrupt routing, or suspend/SMP regressions rather than unit-test failures.
