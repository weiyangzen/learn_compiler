# Research: sources/linux/drivers/irqchip/irq-imgpdc.c

## Purpose
This file implements the Imagination PowerDown Controller interrupt block. It exposes both peripheral wake interrupts and syswake inputs, including wake routing and configurable syswake trigger modes.

## Important APIs/Data Structures
`struct pdc_intc_priv` stores peripheral/syswake counts, parent IRQs, irqdomain, PDC MMIO base, cached route register, and a spinlock. Peripheral IRQs occupy hwirqs below `SYS0_HWIRQ`; syswakes are offset by `SYS0_HWIRQ`. Two generic chips are allocated: one for peripheral routes and one for syswake edge/level handling.

## Control Flow
Probe reads `num-perips` and `num-syswakes`, gathers parent IRQs, creates a 16-line linear domain, allocates generic chips, initializes peripheral and syswake chip types, programs default routing and disabled syswake modes, then installs chained handlers for each peripheral parent and the shared syswake parent. Peripheral parent handlers map one parent line directly to a child hwirq. Syswake handling reads status and enable masks, then dispatches each active syswake child.

## Dependencies
The driver depends on platform resources, OF properties, generic irqchip, raw spinlocks, chained IRQ dispatch, and memory-mapped PDC route/status/configuration registers.

## Integration Points
The platform driver is registered at `core_initcall()` and matches `img,pdc-intc`. `irq_set_irq_wake()` is propagated to the underlying parent IRQs so wake configuration affects standby behavior. `irq_setup_alt_chip()` switches syswake handling between edge and level chip types after trigger configuration.

## Risks
`PDC_IRQ_ROUTE` contains both enable and wake bits, so peripheral mask/unmask uses custom callbacks instead of cached generic mask operations. Syswake and route updates share a spinlock because cached state and hardware must stay synchronized. Firmware property count mismatches or surplus peripheral IRQs cause probe failure.

## Test/Build Signals
Build requires platform driver, OF, generic irqchip, and chained IRQ support. Runtime signals include the initialization info message with perip/syswake counts, successful wake enable propagation, correct edge/level syswake behavior, and no surplus IRQ or out-of-range property errors.
