# Research: sources/linux/drivers/pinctrl/pinctrl-at91.c

## Purpose

`pinctrl-at91.c` implements the older AT91/PIO and PIO3 pinctrl and GPIO support. It registers separate GPIO bank drivers and a pinctrl driver, parses legacy `atmel,pins` groups, applies mux and packed configuration bits, and handles GPIO IRQs with SoC-specific mux operation tables.

## Important APIs and Data Structures

- `struct at91_gpio_chip` wraps a `gpio_chip`, pinctrl GPIO range, MMIO base, clock, parent IRQ, wake/backup masks, and optional linked bank sharing a parent IRQ.
- `struct at91_pinctrl_mux_ops` abstracts SoC differences for peripheral A/B/C/D muxing, glitch/debounce, pull-down, Schmitt, drive strength, slew rate, and IRQ type selection.
- `struct at91_pinctrl` stores parsed DT functions, groups, mux masks, and selected ops.
- `struct at91_pmx_pin`, `struct at91_pin_group`, and `struct at91_pmx_func` hold parsed legacy pin group data.
- `at91_pctrl_ops`, `at91_pmx_ops`, and `at91_pinconf_ops` provide pinctrl, pinmux, and packed pinconf callbacks.
- `at91_gpio_template` and dynamically allocated irq chips provide gpiolib and gpiochip IRQ behavior.

## Control Flow

`at91_pinctrl_init()` registers both platform drivers at `arch_initcall()`. GPIO bank probes run first, using OF aliases to assign bank IDs, mapping bank registers, enabling clocks, setting line names, setting up parent IRQ routing, registering the gpiochip, and storing the bank in global `gpio_chips[]`.

The pinctrl probe defers until all active GPIO banks are registered. It reads `atmel,mux-mask`, counts functions and groups under the pinctrl DT node, parses each function's child groups from `atmel,pins = <bank pin mux config ...>`, builds pin descriptors named by bank, registers pinctrl, then adds each bank's GPIO range.

Mux application validates each group's pins against registered banks and mux mask support, disables interrupts for each pin, writes the appropriate A/B/C/D peripheral selection through the SoC ops table, and disables GPIO mode when selecting a peripheral. Pinconf get/set uses the driver-local packed bit format for pull-up, multidrive, deglitch, pull-down, Schmitt disable, drive strength, output level, slew rate, and debounce.

GPIO IRQ handling masks/unmasks bank bits, supports legacy both-edge-only IRQs or PIO3 edge/level polarity programming, dispatches pending bits from `PIO_ISR & PIO_IMR`, and supports chained multi-bank parent IRQs. GPIO suspend stores interrupt masks, enables wakeup masks, and gates clocks when no wake sources are active; resume restores masks and clocks.

## Dependencies

The driver depends on AT91 register definitions from `pinctrl-at91.h`, OF/platform APIs, clocks, MMIO, gpiolib, pinctrl core, interrupt/chained IRQ infrastructure, PM, and global ordering between GPIO-bank and pinctrl platform devices.

## Integration Points

GPIO bank compatibles include `atmel,at91sam9x5-gpio`, `atmel,at91rm9200-gpio`, and `microchip,sam9x60-gpio`. Pinctrl compatibles include `atmel,sama5d3-pinctrl`, `atmel,at91sam9x5-pinctrl`, `atmel,at91rm9200-pinctrl`, and `microchip,sam9x60-pinctrl`. The pinctrl driver consumes GPIO bank ranges and the GPIO drivers expose pinctrl-backed GPIOs and IRQs.

## Risks

- Global `gpio_chips[]` and `gpio_banks` couple probe ordering and make the driver defer until GPIO banks are ready.
- `at91_pinctrl_parse_functions()` uses a static `grp_index`, which persists across calls and would be fragile for multiple controller instances.
- Packed pinconf bits are driver-local rather than generic `PIN_CONFIG_*` values in `at91_pinconf_set()`.
- Multi-bank IRQ chaining supports only a limited linked list depth before returning `-EINVAL`.
- Several register update paths use relaxed MMIO without explicit locking, relying on pinctrl/gpio/IRQ serialization.

## Test/Build Signals

Build signals require AT91 register headers, GPIO, pinctrl, IRQ, OF, PM, and clock support. Runtime signals include GPIO banks probing before pinctrl, no `-EPROBE_DEFER` after banks are available, valid `atmel,mux-mask` parsing, successful legacy `atmel,pins` state application, GPIO IRQ delivery for supported trigger types, and wake/clock behavior across suspend/resume.
