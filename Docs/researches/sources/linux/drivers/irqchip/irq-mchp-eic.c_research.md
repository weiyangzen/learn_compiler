# Research: sources/linux/drivers/irqchip/irq-mchp-eic.c

## Purpose
This file implements the Microchip SAMA7G5 External Interrupt Controller. The controller provides two external IRQ inputs with configurable polarity/level/edge handling and maps them hierarchically onto parent GIC SPI interrupts.

## Important APIs/Data Structures
`struct mchp_eic` holds MMIO base, peripheral clock, IRQ domain, parent GIC IRQ numbers, saved SCFG registers, and wakeup-source mask. `mchp_eic_chip` delegates ack/eoi/retrigger to the parent while implementing mask, unmask, type, and wake control.

## Control Flow
`mchp_eic_probe()` allocates the singleton state, maps registers, finds the parent domain, enables `pclk`, disables each SCFG slot, parses two parent interrupts, creates a two-entry hierarchical domain, and registers syscore PM. Allocation translates twocell child specs, validates hwirq, normalizes falling/low requests to rising/high parent types, assigns chip data, and allocates the parent GIC SPI. Mask/unmask toggle `MCHP_EIC_SCFG_EN` and parent state. Suspend saves SCFG registers and disables the clock unless a wake source is armed; resume reenables the clock and restores configuration.

## Dependencies
It depends on OF platform irqchip probing, clock framework, syscore PM, GIC SPI binding constants, hierarchical irqdomains, and MMIO accessors.

## Integration Points
The driver is registered through `IRQCHIP_PLATFORM_DRIVER_BEGIN/END` for `"microchip,sama7g5-eic"`. Device-tree children refer to this domain with two-cell interrupt specs.

## Risks
The global `eic` pointer assumes one controller. Wake handling calls `irq_set_irq_wake()` on the stored parent IRQ but does not check the return value. Clock enable failure and parent IRQ parse failures must unwind correctly to avoid leaving partially enabled hardware.

## Test/Build Signals
Signals include successful `pclk` enable, two parent IRQs parsed, child low/falling requests translated to parent high/rising, wake source suspend behavior, and SCFG restoration after resume.
