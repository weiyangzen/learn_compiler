# Research: sources/linux/drivers/gpio/gpio-tb10x.c

## Purpose
This driver exposes Abilis TB10x GPIO hardware and optionally its GPIO interrupt controller. The base GPIO operations are delegated to the generic MMIO GPIO helper, while IRQ support is implemented with an irqdomain and generic irqchip.

## Important APIs/Data Structures
`struct tb10x_gpio` stores the MMIO base, irqdomain, parent IRQ, and `struct gpio_generic_chip`. Key functions are `tb10x_gpio_to_irq()`, `tb10x_gpio_irq_set_type()`, `tb10x_gpio_irq_cascade()`, probe, and remove.

## Control Flow
`tb10x_gpio_probe()` requires an OF node and `abilis,ngpio`, maps the register resource, initializes a generic GPIO chip with data and direction registers, overrides `ngpio`, and registers the gpiochip. If the DT node is an interrupt controller, it requests the parent IRQ, creates a linear irqdomain, allocates generic chips, and maps ack/mask registers to the TB10x change and interrupt-enable registers. The cascade handler reads change and mask registers, intersects them, and dispatches each pending child IRQ.

## Dependencies
The driver depends on OF, platform resources, gpiolib generic MMIO helpers, irqdomain, generic irqchip, and parent interrupt delivery.

## Integration Points
It binds to `abilis,tb10x-gpio`. GPIO consumers use normal gpiolib APIs; interrupt consumers receive mapped child IRQs through `.to_irq` only when `interrupt-controller` is present.

## Risks
Only both-edge interrupts are accepted, so consumers requesting single-edge or level modes fail. The remove path manually frees generic irqchip internals and must match irqdomain allocation behavior. `BIT(ngpio) - 1` in remove can overflow if `ngpio` reaches 32.

## Test/Build Signals
Build requires `CONFIG_GPIO_GENERIC`, OF, and IRQ domain support. Runtime validation should cover GPIO direction/value operations, `abilis,ngpio` parsing, optional no-IRQ mode, and cascaded interrupt dispatch with masked and unmasked pending bits.
