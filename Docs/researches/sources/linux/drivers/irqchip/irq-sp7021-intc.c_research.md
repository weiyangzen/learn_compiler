# Research: sources/linux/drivers/irqchip/irq-sp7021-intc.c

## Purpose
This file implements the Sunplus SP7021 interrupt controller with 224 hardware IRQs routed through two external parent interrupt lines. It also includes a GPIO edge-trigger workaround for hwirqs 120-127.

## Important APIs/Data Structures
The global `sp_intc` object stores two mapped register groups, the irq domain, a raw spinlock, and state bits for GPIO workaround tracking. `sp_intc_chip` implements ack, mask, unmask, and type callbacks. Register macros split type/polarity/priority/mask registers from clear/status/group registers.

## Control Flow
`sp_intc_init_dt()` maps both register groups, maps two parent EXT interrupts, initializes registers to masked, edge, high-active, EXT0 priority, and cleared state, then creates a linear domain. The chained handler reads pending groups for EXT0 or EXT1, dispatches each hwirq, and performs the GPIO workaround by toggling polarity around active emulated-edge states.

## Dependencies
The driver depends on OF address/IRQ mapping, chained IRQ handling, raw MMIO access, irqdomain linear mapping, and generic level/edge handlers.

## Integration Points
The compatible string is `sunplus,sp7021-intc`. Firmware must provide two MMIO regions and two parent IRQs. Downstream device IRQs use two-cell interrupt specifiers translated by `irq_domain_xlate_twocell`.

## Risks
The GPIO workaround changes edge interrupts into level-triggered hardware programming and tracks state in a global bitmap; incorrect ack ordering could lose or repeat GPIO interrupts. The domain map stores `&sp_intc_chip` as chip data rather than controller data, which is harmless for current callbacks but unusual. Missing either parent IRQ aborts initialization.

## Test/Build Signals
The driver is early initialized by `IRQCHIP_DECLARE`. Useful validation includes exercising both EXT parent lines, all register groups, normal level/edge IRQs, and GPIO_INT0-GPIO_INT7 edge cases.
