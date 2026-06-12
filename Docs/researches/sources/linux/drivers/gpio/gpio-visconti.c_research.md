# Research: sources/linux/drivers/gpio/gpio-visconti.c

## Purpose

This file provides GPIO support for Toshiba Visconti SoCs. It uses the generic GPIO MMIO helper for simple data and direction registers, then layers hierarchical interrupt handling on top so GPIO lines 0 through 15 can map to parent GIC interrupts 24 through 39.

## Important APIs/Data Structures

`struct visconti_gpio` stores the mapped register base, a spinlock protecting GPIO interrupt mode/output programming, a `struct gpio_generic_chip`, and the device pointer. Register offsets include `GPIO_DIR`, `GPIO_IDATA`, `GPIO_ODATA`, `GPIO_OSET`, `GPIO_OCLR`, and `GPIO_INTMODE`. IRQ-facing functions include `visconti_gpio_irq_set_type`, `visconti_gpio_child_to_parent_hwirq`, `visconti_gpio_populate_parent_fwspec`, mask/unmask callbacks, and `visconti_gpio_irq_print_chip`.

## Control Flow

Probe allocates private state, maps the MMIO resource, finds the parent interrupt node, converts it to an irq domain, and initializes `gpio_generic_chip` with data, set, clear, and direction-output register addresses. It then configures `priv->chip.gc.irq` as a hierarchical irq chip with parent domain translation and registers the gpio chip through `devm_gpiochip_add_data`. IRQ type changes update hardware output and interrupt-mode registers, then set parent and child irq types.

## Dependencies

The driver depends on gpiolib, `gpio/generic.h`, MMIO accessors, platform resources, OF interrupt discovery, irq domains, generic interrupt flow handlers, spinlocks, and seq_file support for irq chip printing.

## Integration Points

The OF match table binds `"toshiba,gpio-tmpv7708"`. GPIO integration is through the generic MMIO gpio chip. IRQ integration is hierarchical: child GPIO hwirqs are translated to parent hwirqs by adding `BASE_HW_IRQ`, and parent allocation arguments are populated as a three-cell fwspec suitable for the interrupt parent.

## Risks

Only the first 16 child interrupts are valid, so consumers requesting interrupts for higher GPIOs must be rejected. `visconti_gpio_irq_set_type` writes both `GPIO_ODATA` and `GPIO_INTMODE`, so concurrent GPIO output use and interrupt-type configuration share hardware state and rely on the spinlock. Unsupported IRQ types return `-EINVAL`. Missing or unregistered parent irq domains make probe fail.

## Test/Build Signals

Build signals are `MODULE_DEVICE_TABLE(of, visconti_gpio_of_match)`, `module_platform_driver(visconti_gpio_driver)`, and `MODULE_DESCRIPTION("Toshiba Visconti GPIO Driver")`. Runtime checks should include MMIO resource mapping, parent irq-domain discovery, generic GPIO get/set/direction behavior, IRQ type programming for rising/falling/both/level modes, and rejection of invalid child IRQs.
