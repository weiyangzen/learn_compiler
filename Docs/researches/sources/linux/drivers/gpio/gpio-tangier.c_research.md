# Research: sources/linux/drivers/gpio/gpio-tangier.c

## Purpose
This file implements the shared Intel Tangier/Merrifield/Elkhart-style GPIO controller logic. It provides GPIO direction/value operations, pin configuration, chained interrupt handling, wake control, pin range registration, and suspend/resume context save for platform-specific wrappers using `gpio-tangier.h`.

## Important APIs/Data Structures
`struct tng_gpio_context` stores per-32-line saved register state. The public entry point is `devm_tng_gpio_probe()`, exported in namespace `GPIO_TANGIER`; PM ops are exported as `tng_gpio_pm_ops`. GPIO callbacks include `tng_gpio_get()`, `tng_gpio_set()`, direction callbacks, `get_direction`, and `set_config`. The irqchip uses `tng_irq_ack()`, mask/unmask, `tng_irq_set_type()`, and `tng_irq_set_wake()`.

## Control Flow
Register helpers compute the banked MMIO address and bit. Probe allocates context arrays, initializes `gpio_chip`, installs pin range and irqchip metadata, assigns the single parent IRQ, and calls `devm_gpiochip_add_data()`. IRQ type programming writes rising/falling edge registers and level polarity/type registers under a raw spinlock. The chained handler scans every 32-line bank, intersects pending source with mask, and dispatches child IRQs.

## Dependencies
It depends on MMIO, gpiolib, hierarchical GPIO IRQ support, pinctrl generic config for bias, raw spinlocks, PM helpers, and the platform data structures defined in `gpio-tangier.h`.

## Integration Points
Platform-specific drivers provide the register base, parent IRQ, wake register offsets, GPIO count/base, and pin range tables before calling `devm_tng_gpio_probe()`. Consumers see a standard gpiochip plus irqchip.

## Risks
There is no validation that platform-provided `ngpio`, `irq`, or pin ranges match the actual register aperture. `tng_irq_set_type()` accepts `IRQ_TYPE_NONE` only implicitly through clearing fields, and invalid type combinations may leave hardware partly configured. Resume restores GPLR-derived levels through GPSR, which only sets high outputs and may not clear lines that changed while suspended.

## Test/Build Signals
Build requires gpiolib, IRQ support, pinctrl, and PM. Runtime signals include successful exported-helper users, interrupt type tests for edge and level modes, wake enable/disable register changes, and suspend/resume preserving direction, output, mask, and wake state.
