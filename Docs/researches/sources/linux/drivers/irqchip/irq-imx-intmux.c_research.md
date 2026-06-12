# Research: sources/linux/drivers/irqchip/irq-imx-intmux.c

## Purpose
This file implements the NXP i.MX INTMUX controller, where each output channel multiplexes 32 interrupt sources into one parent interrupt line.

## Important APIs/Data Structures
`struct intmux_data` stores shared registers, clock, channel count, spinlock, and a flexible array of per-channel `struct intmux_irqchip_data`. Each channel has its own irqdomain, parent IRQ, saved enable register, and channel index. `imx_intmux_irq_chip` provides source mask/unmask operations.

## Control Flow
Probe counts platform IRQs as channels, maps registers, enables the IPG clock, sets up runtime PM, and for each channel creates a 32-line linear domain, disables all source enables, and installs a chained handler. The handler reads the channel pending register and dispatches each set source bit through that channel's domain. Runtime suspend saves each channel enable register and disables the clock; resume restores the clock and saved enables.

## Dependencies
The driver depends on platform IRQs, OF IRQ parsing, clock and runtime PM APIs, chained IRQ dispatch, irqdomain selection, and INTMUX channel enable/pending registers.

## Integration Points
It is a built-in platform driver matching `fsl,imx-intmux`. Domain selection uses the second interrupt specifier cell to route allocations to the correct channel domain. `irq_domain_set_pm_device()` ties child IRQ use to device PM.

## Risks
A separate domain per channel means selector correctness is essential; wrong channel cells can allocate from the wrong domain. Probe only cleans up partially by disabling the clock on errors, so early failure after some chained handlers would be sensitive. Register access must be protected by the shared spinlock during mask/unmask.

## Test/Build Signals
Build requires OF, platform driver, clock, runtime PM, and chained IRQ support. Runtime signals include successful probe for up to eight channels, correct channel selection from two-cell specs, pending-bit dispatch, and restored enables after runtime/system PM.
