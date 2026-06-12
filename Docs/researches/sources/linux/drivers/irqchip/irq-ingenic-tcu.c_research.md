# Research: sources/linux/drivers/irqchip/irq-ingenic-tcu.c

## Purpose
This file implements the IRQ controller portion of Ingenic JZ47xx Timer/Counter Unit devices. It exposes timer interrupt flags through a 32-line irqdomain and handles multiple possible parent interrupt layouts.

## Important APIs/Data Structures
`struct ingenic_tcu` stores the regmap, clock pointer, irqdomain, parent IRQ count, and parent IRQ numbers. The generic chip uses TCU mask-set, mask-clear, and flag-clear registers. Custom callbacks combine ack and enable/disable writes through regmap while maintaining generic chip mask cache.

## Control Flow
Initialization obtains the TCU regmap, validates the `interrupts` property count, creates a 32-line linear domain, allocates one generic chip, configures custom mask/unmask/mask-ack callbacks, masks all timer interrupts, maps each parent IRQ, and installs the same chained cascade handler for all parents. The cascade handler reads flags and masks, filters disabled flags, and dispatches every active timer bit.

## Dependencies
The driver depends on MFD/syscon regmap access for the TCU, OF IRQ parsing, generic irqchip infrastructure, and chained IRQ handling.

## Integration Points
`IRQCHIP_DECLARE()` entries bind several Ingenic TCU compatibles. The same handler supports older layouts with separate timer parent lines and newer layouts with shared parent lines. Child timer drivers consume interrupts from the TCU irqdomain.

## Risks
The parent IRQ count is capped at three and invalid `interrupts` properties abort probe. Regmap writes are used for hardware side-effect registers, so callback ordering matters: unmask acknowledges before enabling, and mask-ack clears then disables. Shared parent interrupts rely on status filtering to avoid false dispatch.

## Test/Build Signals
Build signals include Ingenic MFD/regmap and OF irqchip support. Runtime signals include successful chained handler installation for all parent IRQs, proper masking of all TCU lines at boot, and correct timer interrupt delivery for each SoC-compatible layout.
