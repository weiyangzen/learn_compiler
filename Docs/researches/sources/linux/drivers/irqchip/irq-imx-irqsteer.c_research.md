# Research: sources/linux/drivers/irqchip/irq-imx-irqsteer.c

## Purpose
This file implements the NXP i.MX IRQSTEER block, which steers many input interrupts into a set of output parent IRQs and exposes them through one linear irqdomain.

## Important APIs/Data Structures
`struct irqsteer_data` stores MMIO registers, clock, parent IRQ array, IRQ/domain counts, saved masks, PM device pointer, and device-type quirks. `struct irqsteer_devtype_data` records the `IRQSTEER_QUIRK_NO_CHANCTRL` quirk for variants without `CHANCTRL`. `imx_irqsteer_irq_chip` implements mask/unmask and PM-aware bus lock callbacks.

## Control Flow
Probe reads `fsl,num-irqs` and `fsl,channel`, derives the number of 32-bit mask registers and parent outputs, enables the clock, optionally programs `CHANCTRL`, creates a linear domain, maps parent IRQs, and installs chained handlers. A parent handler finds the output's hwirq base, reads up to two 32-bit status registers for that output, and dispatches active child hwirqs. PM save/restore preserves mask registers and reprograms channel steering when present.

## Dependencies
The driver depends on OF properties, platform IRQs, clock and runtime PM APIs, generic irqdomain translation, chained IRQ helpers, and SoC-specific IRQSTEER register layout.

## Integration Points
It is a built-in platform driver matching `fsl,imx-irqsteer` and `nxp,s32n79-irqsteer`. Child interrupt users use one-cell hwirq specs. `irq_domain_set_pm_device()` and irq bus lock/unlock integrate child interrupt operations with runtime PM.

## Risks
`reg_num` is derived by integer division of `fsl,num-irqs`; non-multiple-of-32 values need careful firmware validation. A parent IRQ that cannot be mapped stops installation silently at the loop break, so mismatched IRQ count can reduce coverage. Variants without `CHANCTRL` must not receive channel-control writes.

## Test/Build Signals
Build signals include OF platform, PM, and clock support. Runtime signals include correct output-to-hwirq-base mapping, active-bit dispatch across all configured outputs, PM restore of masks, and absence of clock or match-data probe errors.
