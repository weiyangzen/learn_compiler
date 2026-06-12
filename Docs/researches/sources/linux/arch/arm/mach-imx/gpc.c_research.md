# Research: sources/linux/arch/arm/mach-imx/gpc.c

## Purpose
- This file implements low-level power-management or system-control logic for Freescale/NXP i.MX platforms.
- It coordinates the hardware blocks that gate clocks, memory, interrupts, reset, or CPU power states during idle, suspend, restart, or hotplug sequences.

## Important APIs/Data Structures
- Key functions include `imx_gpc_set_arm_power_up_timing`, `imx_gpc_set_arm_power_down_timing`, `imx_gpc_set_arm_power_in_lpm`, `imx_gpc_set_l2_mem_power_in_lpm`, `imx_gpc_pre_suspend`, `imx_gpc_post_resume`, `imx_gpc_irq_set_wake`, `imx_gpc_mask_all`.
- Important local data definitions include `irq_data`, `irq_chip`, `irq_domain`, `irq_fwspec`, `irq_domain_ops`, `device_node`, `GPC_CNTR`, `GPC_IMR1`, `GPC_PGC_CPU_PDN`, `GPC_PGC_CPU_PUPSCR`.

## Control Flow
- It registers an irqchip init entry through `IRQCHIP_DECLARE(imx_gpc, "fsl,imx6q-gpc", ...)`, so control begins when OF interrupt setup matches the compatible string.
- The runtime path is organized around helpers such as `imx_gpc_set_arm_power_up_timing`, `imx_gpc_set_arm_power_down_timing`, and `imx_gpc_set_arm_power_in_lpm`, which sequence register setup and then hand off to generic kernel infrastructure.
- Most operations are one-way hardware bring-up or state transitions rather than reusable library-style calls, so ordering is an important part of the design.

## Dependencies
- The file depends on kernel and ARM headers such as <linux/io.h>, <linux/irq.h>, <linux/irqchip.h>, <linux/of.h>, <linux/of_address.h>, <linux/of_irq.h>, "common.h", "hardware.h".
- It also depends on sibling i.MX helpers declared in local headers like `common.h`, `hardware.h`, or interrupt/PM support files selected by the machine Makefile.

## Integration Points
- The Linux irqdomain and irqchip layers integrate with this file through the OF-declared interrupt-controller registration.

## Risks
- The code directly programs MMIO or port-mapped registers, so ordering mistakes, bad offsets, or wrong compatible matches can cause early-boot failures that are difficult to diagnose.
- Interrupt-controller mistakes can be system-wide because masking, wakeup, and hierarchy bugs affect every downstream device that relies on the domain.
- Most logic here is board- or SoC-specific and validated on real hardware, so behavior can be hard to confirm in generic build-only environments.

## Test/Build Signals
- Runtime validation for this file usually comes from booting a Freescale/NXP i.MX machine path and exercising the initialization hook or exported helper it defines.
- Common failure modes are early boot hangs, missing device registration, incorrect interrupt routing, or suspend/SMP regressions rather than unit-test failures.
