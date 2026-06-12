# Research: sources/linux/drivers/gpio/gpio-tqmx86.c

## Purpose
This driver exposes the TQ-Systems TQMx86 PLD GPIO block: four output-capable lines and four input lines with optional interrupts on input lines. It supports software-emulated both-edge interrupts.

## Important APIs/Data Structures
`struct tqmx86_gpio_data` embeds the gpiochip, I/O base, optional parent IRQ, raw spinlock, output bitmap shadow, and per-line `irq_type` state. Register constants cover data direction, data, interrupt configuration, and interrupt status.

## Control Flow
Probe maps the I/O port resource, initializes direction and output hardware state, fills the gpiochip, enables runtime PM, and if a parent IRQ exists, installs a gpio irqchip with a valid mask that permits only GPIOs 4-7 as IRQs. GPIO set/direction operations update hardware under a raw spinlock. IRQ mask/unmask toggles an internal unmasked bit and rewrites the GPIIC register. Both-edge interrupts are implemented by reconfiguring the active edge based on current input after every interrupt.

## Dependencies
It depends on platform I/O resources, `devm_ioport_map()`, raw spinlocks, runtime PM hooks required by irqdomain PM, gpiolib IRQ helpers, and optional parent IRQ resources.

## Integration Points
The driver binds as `tqmx86-gpio`, likely a child of a TQMx86 MFD/PLD device. It sets `chip->parent` to the platform parent rather than the child device.

## Risks
Output state is forcibly initialized to zero because hardware readback is unavailable. IRQs are valid only for input half of the chip, so wrong consumers fail via valid mask. Both-edge emulation depends on timely status clearing and reconfiguration.

## Test/Build Signals
Build requires I/O port support and gpiolib IRQ infrastructure. Runtime validation should cover no-IRQ and IRQ-enabled platforms, input-only IRQ mask, both-edge toggling, runtime PM domain association, and stable output shadowing.
