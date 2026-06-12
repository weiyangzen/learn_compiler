# Research: sources/linux/arch/arm/mach-imx/tzic.c

## Purpose
- This file provides interrupt-controller glue for the Freescale/NXP i.MX machine layer.
- It translates SoC-specific interrupt hardware into Linux irqdomain, irqchip, FIQ, wakeup, and exception-entry behavior.

## Important APIs/Data Structures
- Key functions include `tzic_set_irq_fiq`, `tzic_irq_suspend`, `tzic_irq_resume`, `tzic_init_gc`, `tzic_handle_irq`, `tzic_init_dt`, `tzic_enable_wake`.
- Important local data definitions include `irq_domain`, `irq_data`, `irq_chip_generic`, `mxc_extra_irq`, `irq_chip_type`, `pt_regs`, `device_node`, `TZIC_INTCNTL`, `TZIC_INTTYPE`, `TZIC_IMPID`.

## Control Flow
- It registers an irqchip init entry through `IRQCHIP_DECLARE(tzic, "fsl,tzic", ...)`, so control begins when OF interrupt setup matches the compatible string.
- The runtime path is organized around helpers such as `tzic_set_irq_fiq`, `tzic_irq_suspend`, and `tzic_irq_resume`, which sequence register setup and then hand off to generic kernel infrastructure.
- Most operations are one-way hardware bring-up or state transitions rather than reusable library-style calls, so ordering is an important part of the design.

## Dependencies
- The file depends on kernel and ARM headers such as <linux/init.h>, <linux/device.h>, <linux/errno.h>, <linux/io.h>, <linux/irqchip.h>, <linux/irqdomain.h>, <linux/of.h>, <linux/of_address.h>.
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
