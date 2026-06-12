# Research: sources/linux/arch/arm/mach-imx/irq-common.c

## Purpose
- This file provides interrupt-controller glue for the Freescale/NXP i.MX machine layer.
- It translates SoC-specific interrupt hardware into Linux irqdomain, irqchip, FIQ, wakeup, and exception-entry behavior.

## Important APIs/Data Structures
- Key functions include `mxc_set_irq_fiq`.
- Important local data definitions include `irq_chip_generic`, `mxc_extra_irq`, `irq_data`.
- Symbols exported to other machine code include `mxc_set_irq_fiq`.

## Control Flow
- The runtime flow centers on `mxc_set_irq_fiq` and the registration or callback sites that invoke it from the machine framework.
- Static registration hooks include `EXPORT_SYMBOL(mxc_set_irq_fiq)`, which place the code on early-boot, arch-init, or subsystem-init execution paths.
- Most operations are one-way hardware bring-up or state transitions rather than reusable library-style calls, so ordering is an important part of the design.

## Dependencies
- The file depends on kernel and ARM headers such as <linux/module.h>, <linux/irq.h>, <linux/platform_data/asoc-imx-ssi.h>, "irq-common.h".
- It also depends on sibling i.MX helpers declared in local headers like `common.h`, `hardware.h`, or interrupt/PM support files selected by the machine Makefile.

## Integration Points
- Other machine files integrate with it through exported helpers like `mxc_set_irq_fiq`.
- Kernel initcall registration is another explicit integration point because it controls when the file's setup runs relative to the rest of the platform.

## Risks
- Interrupt-controller mistakes can be system-wide because masking, wakeup, and hierarchy bugs affect every downstream device that relies on the domain.
- Most logic here is board- or SoC-specific and validated on real hardware, so behavior can be hard to confirm in generic build-only environments.

## Test/Build Signals
- Runtime validation for this file usually comes from booting a Freescale/NXP i.MX machine path and exercising the initialization hook or exported helper it defines.
- Common failure modes are early boot hangs, missing device registration, incorrect interrupt routing, or suspend/SMP regressions rather than unit-test failures.
