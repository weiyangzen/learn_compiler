# Research: sources/linux/drivers/gpio/gpio-uniphier.c

## Purpose
This driver exposes Socionext UniPhier GPIO ports and a hierarchical GPIO IRQ domain for the subset of GPIO lines that can act as interrupts.

## Important APIs/Data Structures
`struct uniphier_gpio_priv` stores the gpiochip, embedded irqchip, child irqdomain, MMIO base, spinlock, and flexible saved register array for PM. Helpers translate GPIO offsets into banks, masks, and non-contiguous register offsets. IRQ ranges are described by DT property `socionext,interrupt-ranges`.

## Control Flow
Probe finds the parent interrupt domain, reads `ngpios`, allocates enough saved-register storage, maps MMIO, initializes gpiochip callbacks and irqchip methods, initializes IRQ filter timing, registers the gpiochip, and creates a hierarchical child irqdomain. GPIO writes update bank registers under a spinlock. `to_irq()` builds an fwspec for GPIO offsets at or above `UNIPHIER_GPIO_IRQ_OFFSET`. IRQ allocation maps child hwirqs to parent AIDET hwirqs through the DT interrupt range property.

## Dependencies
It depends on OF IRQ discovery, hierarchical irqdomains, gpiolib, DT binding constants from `uniphier-gpio.h`, platform MMIO resources, and system sleep PM.

## Integration Points
It binds to `socionext,uniphier-gpio`. Its parent interrupt controller is UniPhier AIDET, and both-edge child interrupts are represented to the parent as falling edge while enabling a local filter/mode bit.

## Risks
Both-edge support requires enabling a shared noise filter period, which may affect all IRQ lines. `socionext,interrupt-ranges` is mandatory for IRQ allocation but only discovered when an IRQ is requested. GPIO offsets below `UNIPHIER_GPIO_IRQ_OFFSET` cannot map to IRQs.

## Test/Build Signals
Build requires OF, irqdomain hierarchy, and gpiolib. Runtime validation should cover bank register discontinuity around IRQ registers, `set_multiple()`, interrupt-ranges translation, both-edge filter behavior, and suspend/resume register restoration.
