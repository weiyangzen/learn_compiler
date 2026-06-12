# Research: sources/linux/drivers/gpio/gpio-cadence.c

## Purpose
Cadence GPIO platform driver for up to 32 GPIOs, with optional parent IRQ support and a quirk for Axiado AX3000 platforms where boot firmware already configured pinmux state.

## Important APIs and Data Structures
`struct cdns_gpio_chip` embeds `gpio_generic_chip`, stores MMIO `regs`, saved bypass state, and quirk data. Register definitions cover direction, output value, input value, bypass, and IRQ configuration. `cdns_gpio_quirks` controls whether initialization is skipped.

## Control Flow
Probe maps the register block, reads optional `ngpios`, obtains match-data quirks, optionally sets all pins as inputs before generic-chip initialization, then registers GPIO callbacks. Request clears bypass mode for the line; free restores original bypass bits. If a platform IRQ exists, the driver configures a gpio irqchip whose chained handler reads `IRQ_STATUS & ~IRQ_MASK` and dispatches mapped child IRQs. Remove restores original bypass mode.

## Dependencies
Depends on platform resources, OF match data, clocks via `devm_clk_get_enabled()`, generic GPIO, and optional interrupt-controller plumbing through `gpio_irq_chip`.

## Integration Points
Compatible strings are `cdns,gpio-r1p02` and `axiado,ax3000-gpio`. GPIO consumers use the registered generic gpiochip; IRQ consumers use the hierarchical gpiochip IRQ domain when a parent IRQ is supplied.

## Risks
`ngpios` above 32 is rejected, but missing `ngpios` defaults to 32. The AX3000 `skip_init` quirk avoids changing direction, output-enable, and bypass registers, so runtime behavior depends on firmware state. Interrupt status is read but no explicit ack callback is provided in this file.

## Test and Build Signals
Build requires GPIO generic, clock, OF, and IRQ support. Runtime signals include `ngpios` validation, peripheral clock acquisition, gpiochip registration, bypass restoration on remove, and IRQ type programming for all supported trigger modes.
