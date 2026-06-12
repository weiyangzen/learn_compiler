# Research: sources/linux/drivers/bcma/driver_gpio.c

## Purpose

This file exposes BCMA ChipCommon GPIOs through gpiolib and, on supported built-in SoC configurations, through an interrupt-capable GPIO irqchip. It converts BCMA register operations into the standard Linux GPIO controller interface.

## Important APIs/Data Structures

- GPIO operations:
  - `bcma_gpio_get_value()`
  - `bcma_gpio_set_value()`
  - `bcma_gpio_direction_input()`
  - `bcma_gpio_direction_output()`
  - `bcma_gpio_request()`
  - `bcma_gpio_free()`
- IRQ support (conditionally compiled for BCM47xx/BCM5301X built-in cases):
  - `bcma_gpio_irq_unmask()`
  - `bcma_gpio_irq_mask()`
  - `bcma_gpio_irq_handler()`
  - `bcma_gpio_irq_init()`
  - `bcma_gpio_irq_exit()`
- Public lifecycle:
  - `bcma_gpio_init()`
  - `bcma_gpio_unregister()`

## Control Flow

- Basic GPIO ops are thin wrappers around ChipCommon GPIO helper functions from `driver_chipcommon.c`.
- `bcma_gpio_request()` forces the pin under ChipCommon control, clears pulldown, and enables pullup; `bcma_gpio_free()` removes the pullup.
- On supported SoC builds, IRQ initialization requests the parent hardware IRQ, disables all GPIO interrupt mask bits initially, enables the ChipCommon GPIO interrupt source, and configures the embedded `gpio_irq_chip`.
- The IRQ handler reads input, mask, and polarity registers, computes active interrupts, dispatches each asserted line through `generic_handle_domain_irq_safe()`, and updates polarity for edge-like behavior.
- `bcma_gpio_init()` fills the `gpio_chip` structure, chooses pin count based on chip ID, chooses either an absolute base or dynamic numbering based on host/build environment, initializes IRQ support, and registers the chip with gpiolib.
- `bcma_gpio_unregister()` removes the irqchip support and then the gpiochip.

## Dependencies

- Depends on gpiolib, optional gpiolib irqchip support, BCMA ChipCommon GPIO helpers, and the parent BCMA bus/core state.
- Uses `dev_fwnode(&cc->core->dev)` so the GPIO chip can participate in firmware-node based lookup.

## Integration Points

- This is the gpiolib-facing consumer of the GPIO helper APIs exported by `driver_chipcommon.c`.
- On SoC systems, it bridges BCMA GPIO interrupts into the generic IRQ domain model.
- The chosen `gpio_chip.base` policy supports stable numbering on built-in SoC/MIPS-style systems while allowing dynamic numbering elsewhere.

## Risks

- IRQ support is configuration-sensitive and only active for certain built-in platforms; behavior differs materially between SoC and non-SoC environments.
- Edge handling depends on polarity flips in the interrupt handler, so subtle logic changes can cause stuck or missed interrupts.
- GPIO numbering policy is intentionally split between absolute and dynamic bases; userspace assumptions may depend on that choice.

## Test/Build Signals

- Build inclusion depends on `CONFIG_BCMA_DRIVER_GPIO`.
- Successful `gpiochip_add_data()` registration and, on supported systems, requested parent IRQ setup are concrete runtime signals.
- Failures will surface as inability to register the chip or missing GPIO IRQ behavior.
