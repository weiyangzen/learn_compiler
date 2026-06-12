# Research: sources/linux/drivers/pinctrl/spear/pinctrl-plgpio.c

## Purpose

This file implements the SPEAr PLGPIO controller as a GPIO chip with optional interrupt support, pinctrl coordination, clock handling, register remapping quirks, and suspend/resume context save/restore.

## Important APIs/Data Structures

`struct plgpio` stores the regmap, optional clock, GPIO chip, lock, optional pin-to-offset and offset-to-pin converters, register-offset metadata, and sleep context. `struct plgpio_regs` stores offsets for enable, write-data, direction, read-data, interrupt-enable, masked-interrupt-status, and edge-interrupt-type registers. GPIO callbacks include request/free, direction input/output, get, and set. IRQ integration uses `plgpio_irqchip`, `plgpio_irq_handler`, and gpiochip IRQ helpers.

## Control Flow

Probe allocates state, resolves a regmap either through a `regmap` phandle or the device node itself, parses DT register offsets and ngpio, gets an optional clock, prepares sleep context, initializes the gpio_chip, prepares the clock, optionally wires a parent IRQ, and registers the gpiochip. GPIO request asks pinctrl for the pin, enables the clock, safely sets input direction, and enables the GPIO if an enable register exists. IRQ handling scans MIS registers, clears pending bits, translates offsets for SPEAr310 when needed, and dispatches domain IRQs. Suspend saves register blocks; resume restores them while preserving non-GPIO bits in the final partial register.

## Dependencies

The file depends on Linux GPIO, IRQ, pinctrl consumer, regmap/syscon, clk, OF, platform, and PM APIs. DT properties include `st-plgpio,ngpio`, register offset properties, optional `st-plgpio,eit-reg`, optional `regmap` phandle, and platform compatibility such as `"st,spear310"` for special mapping.

## Integration Points

It integrates with SPEAr pinctrl through `pinctrl_gpio_request` and `pinctrl_gpio_free`. It registers as a platform driver for `"st,spear-plgpio"` at `subsys_initcall`, and uses gpiolib IRQ infrastructure when a parent IRQ is present.

## Risks

The `REG_OFFSET` macro advances by `sizeof(int *)`, which varies with pointer width; that is unusual for MMIO register stride and should be validated against platform assumptions. Error handling in `plgpio_request` calls `pinctrl_gpio_free(chip, offset)` after `offset` may have been translated, which may not match the original GPIO number. SPEAr310 mapping leaves unsupported pin ranges returning `-1`; all paths must handle that consistently. IRQ type support is limited to level-high when no EIT register exists and rising/falling edge otherwise.

## Test/Build Signals

Build signals include `CONFIG_PINCTRL_SPEAR_PLGPIO=y` with GPIOLIB IRQ support. Runtime tests should cover DT parsing with and without optional registers, GPIO request/free, direction and value operations, SPEAr310 remapping, parent IRQ dispatch, IRQ type validation, clock prepare/enable/disable, and suspend/resume restore on partial final registers.
