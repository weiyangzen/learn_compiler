# Research: sources/linux/arch/arm/mach-imx/pm-imx6.c

## Purpose
- This file implements low-level power-management or system-control logic for Freescale/NXP i.MX platforms.
- It coordinates the hardware blocks that gate clocks, memory, interrupts, reset, or CPU power states during idle, suspend, restart, or hotplug sequences.

## Important APIs/Data Structures
- Key functions include `imx6_set_int_mem_clk_lpm`, `imx6_enable_rbc`, `imx6q_enable_wb`, `imx6_set_lpm`, `imx6q_suspend_finish`, `imx6q_pm_enter`, `imx6q_pm_valid`, `imx6_pm_get_base`.
- Important local data definitions include `imx6_pm_base`, `imx6_pm_socdata`, `imx6_cpu_pm_info`, `mxc_cpu_pwr_mode`, `platform_suspend_ops`, `device_node`, `resource`, `platform_device`, `gen_pool`, `regmap`.

## Control Flow
- The runtime path is organized around helpers such as `imx6_set_int_mem_clk_lpm`, `imx6_enable_rbc`, and `imx6q_enable_wb`, which sequence register setup and then hand off to generic kernel infrastructure.
- Most operations are one-way hardware bring-up or state transitions rather than reusable library-style calls, so ordering is an important part of the design.

## Dependencies
- The file depends on kernel and ARM headers such as <linux/clk/imx.h>, <linux/delay.h>, <linux/init.h>, <linux/io.h>, <linux/irq.h>, <linux/genalloc.h>, <linux/irqchip/arm-gic.h>, <linux/mfd/syscon.h>.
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
