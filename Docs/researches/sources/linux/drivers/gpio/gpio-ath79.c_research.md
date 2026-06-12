# Research: sources/linux/drivers/gpio/gpio-ath79.c

## Purpose
This driver supports Atheros/Qualcomm ATH79-family GPIO controllers. It uses generic MMIO GPIO support for basic I/O and adds optional interrupt-controller functionality.

## Important APIs/Data Structures
- `struct ath79_gpio_ctrl` stores the generic GPIO chip, MMIO base, and output-enable polarity.
- Register macros define output enable, input, set, clear, interrupt enable/type/polarity/pending/mask.
- `ath79_gpio_irqchip` supplies IRQ mask, unmask, enable, disable, and type programming.

## Control Flow
`ath79_gpio_probe()` reads `ngpios`, detects whether output-enable polarity is inverted for `qca,ar9340-gpio`, maps registers, initializes `gpio_generic_chip`, optionally configures a parent IRQ and GPIO IRQ chip, and registers the chip. IRQ handling reads pending bits and dispatches child GPIO IRQs.

## Dependencies
The driver depends on platform devices, OF/property data, gpiolib generic MMIO helpers, interrupt handling, and MMIO accessors.

## Integration Points
It is built by `CONFIG_GPIO_ATH79` and binds to `qca,ar7100-gpio` and `qca,ar9340-gpio`. Optional firmware property `interrupt-controller` enables IRQ integration.

## Risks
`ngpios` must be less than 32 and match hardware. Output-enable polarity differs between variants, so compatible matching directly affects direction behavior. Optional IRQ setup must not assume an IRQ when firmware did not declare interrupt-controller support.

## Test/Build Signals
Build coverage checks generic GPIO and IRQ APIs. Runtime probe should parse `ngpios`, map MMIO, register a GPIO chip, and optionally dispatch interrupts from the parent IRQ.
