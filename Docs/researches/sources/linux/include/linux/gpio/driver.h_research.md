# Research: sources/linux/include/linux/gpio/driver.h

## Purpose
This header defines the primary gpiolib provider interface: `struct gpio_chip` for GPIO controllers and `struct gpio_irq_chip` for controllers that also expose GPIO-backed interrupts.

## Important APIs/Data Structures
`struct gpio_chip` carries controller identity, parent/fwnode ownership, line count, optional fixed base, names, sleep capability, GPIO callbacks, pin-range setup, timestamp hooks, and optional OF translation fields. `struct gpio_irq_chip` describes IRQ chip/domain integration, parent IRQ routing, valid interrupt masks, hierarchical IRQ-domain callbacks, and saved IRQ callbacks. `union gpio_irq_fwspec` abstracts parent IRQ allocation arguments.

## Control Flow
A provider fills a `gpio_chip`, implements relevant request, direction, get, set, config, and optional IRQ callbacks, then registers it through gpiolib code outside this header. If `CONFIG_GPIOLIB_IRQCHIP` is enabled, the embedded `irq` member lets registration also install an IRQ domain after optional hardware initialization and valid-mask setup.

## Dependencies
The interface depends on gpiolib internal definitions, IRQ domains, IRQ chips, pinctrl, firmware property nodes, lockdep, spinlock types, and optional MSI and OF GPIO support.

## Integration Points
GPIO controller drivers implement this contract. Consumers reach the chip through descriptor APIs, firmware lookup, device tree translation, and `gpiod_to_irq()`. Pinctrl drivers integrate through `add_pin_ranges`, OF translation, and pin configuration packing.

## Risks
Callback sleep rules matter: `to_irq()` must not sleep, while request/free may. Static GPIO bases are deprecated. Active-low handling belongs in gpiolib consumers, not physical get/set callbacks. IRQ valid masks must match hardware or invalid lines can be exposed.

## Test/Build Signals
Build signals include `CONFIG_GPIOLIB`, `CONFIG_GPIOLIB_IRQCHIP`, `CONFIG_IRQ_DOMAIN_HIERARCHY`, and `CONFIG_OF_GPIO` permutations. Runtime signals include successful chip registration, line direction/value operations, IRQ mapping, and correct behavior for invalid IRQ-capable lines.
