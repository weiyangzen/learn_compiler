# Research: sources/linux/arch/arm/plat-orion/gpio.c

## Purpose
This file implements the Orion GPIO controller driver and its interrupt support. It exposes GPIO lines to gpiolib, adds Orion-specific helpers for line validity and blinking, and builds a secondary IRQ domain layered on top of the SoC's grouped GPIO interrupt signals.

## Important APIs/data structures
- Core state is `struct orion_gpio_chip`, which combines:
  - `struct gpio_chip chip`
  - a spinlock
  - MMIO base
  - valid input/output bitmasks
  - IRQ mask offset and secondary IRQ base
  - an `irq_domain`
- Public Orion-specific entry points:
  - `orion_gpio_set_unused`
  - `orion_gpio_set_valid`
  - `orion_gpio_set_blink`
  - `orion_gpio_led_blink_set`
  - `orion_gpio_init`
- Internal register accessors abstract the MMIO layout: `GPIO_OUT`, `GPIO_IO_CONF`, `GPIO_BLINK_EN`, `GPIO_IN_POL`, `GPIO_DATA_IN`, `GPIO_EDGE_CAUSE`, `GPIO_EDGE_MASK`, `GPIO_LEVEL_MASK`.
- Gpiolib callbacks include request, direction, get, set, and `to_irq`.

## Control flow
- GPIO data path:
  1. Gpiolib calls the chip callbacks.
  2. Validation gates the request or direction change using `valid_input` and `valid_output`.
  3. Register updates happen under `ochip->lock` for direction, output level, and blink control.
- IRQ setup path in `orion_gpio_init`:
  1. Fill a new `orion_gpio_chip` slot.
  2. Register the `gpio_chip`.
  3. Mask and clear all GPIO interrupts.
  4. Attach chained handlers to up to four parent IRQs, each handling a bank of eight lines.
  5. Allocate a generic IRQ chip with separate chip types for level and edge handling.
  6. Create a legacy IRQ domain that maps secondary hardware IRQ numbers to Linux IRQs.
- Runtime IRQ flow:
  1. Parent IRQ invokes `gpio_irq_handler`.
  2. Handler computes pending causes from level and edge sources.
  3. For each asserted line, it optionally flips polarity for both-edge mode and dispatches `generic_handle_irq`.

## Dependencies
- Depends on gpiolib, irqdomain, generic IRQ-chip infrastructure, OF helpers, MMIO accessors, and LED GPIO helpers.
- Uses declarations from `plat/orion-gpio.h`.
- Relies on generic kernel helpers such as `irq_create_mapping`, `irq_setup_alt_chip`, `irq_alloc_generic_chip`, and `irq_domain_create_legacy`.

## Integration points
- `orion_gpio_init` is the platform entry point declared in `include/plat/orion-gpio.h`.
- `mpp.c` integrates with this file through `orion_gpio_set_valid`, using MPP configuration to decide which pins are legal GPIO inputs or outputs.
- LED class integration is explicit through `orion_gpio_led_blink_set`, allowing the controller's hardware blink capability to back LED blinking.
- Board or SoC code must provide base addresses, global GPIO numbering, IRQ parent lines, and the correct mask register offset.

## Risks
- Both-edge interrupt emulation works by toggling polarity after observing an edge, which the file itself notes is race-prone.
- GPIO validity is stored in bitmasks and not enforced by hardware; incorrect MPP configuration can make the logical GPIO API accept impossible pins or reject real ones.
- The driver assumes at most two GPIO chips via the static `orion_gpio_chips[2]` array.
- Initialization failure handling is minimal; for example, `gpiochip_add_data` and IRQ-domain creation are not recovered from gracefully.

## Test/build signals
- Build requires `CONFIG_GPIOLIB`, as wired by the platform Makefile.
- Functional validation should cover:
  - input/output direction and value readback
  - LED blink enable/disable transitions
  - `to_irq` mapping for valid pins
  - edge, level, and both-edge interrupt behavior
- Debugfs support via `orion_gpio_dbg_show` offers a built-in runtime inspection signal for line mode, value, and interrupt masking state.
