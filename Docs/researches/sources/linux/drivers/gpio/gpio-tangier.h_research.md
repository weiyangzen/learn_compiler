# Research: sources/linux/drivers/gpio/gpio-tangier.h

## Purpose
This header defines the shared platform contract for Intel Tangier-family GPIO controller users. It lets platform-specific code describe MMIO, IRQ, wake registers, pin ranges, and GPIO numbering while reusing the implementation in `gpio-tangier.c`.

## Important APIs/Data Structures
`struct tng_wake_regs` stores platform-specific wake mask/source/secure-input offsets. `struct tng_gpio_pinrange` and the `GPIO_PINRANGE()` macro describe GPIO-to-pinctrl pin mappings. `struct tng_gpio_pin_info` groups those ranges with a pinctrl device name. `struct tng_gpio_info` describes GPIO base, count, and first IRQ. `struct tng_gpio` is the main private object passed to `devm_tng_gpio_probe()`.

## Control Flow
The header itself has no executable control flow. Its declarations shape the initialization path: a platform driver fills `struct tng_gpio`, including `reg_base`, `irq`, `wake_regs`, `pin_info`, and `info`, then calls `devm_tng_gpio_probe()`. System sleep callbacks are supplied through the exported `tng_gpio_pm_ops`.

## Dependencies
It depends on Linux gpiochip definitions, PM ops, raw spinlock types, fixed-width integer types, and an opaque `struct device`. It also references an opaque `struct tng_gpio_context` allocated by the implementation.

## Integration Points
This header is the integration boundary between platform-specific Tangier variants and the shared GPIO code. Wake register constants are provided for Elkhart Lake and Merrifield layouts.

## Risks
Incorrect platform data can silently mis-map GPIOs or wake registers because the header does not encode validation. `GPIO_PINRANGE()` computes `npins` as inclusive `gend - gstart + 1`, so callers must pass true endpoint values, not counts.

## Test/Build Signals
Build signals are external users compiling against `devm_tng_gpio_probe()` and `tng_gpio_pm_ops` in the `GPIO_TANGIER` namespace. Runtime validation belongs to the consumer driver: correct pinctrl ranges, correct wake offsets, and interrupt numbering must match hardware.
