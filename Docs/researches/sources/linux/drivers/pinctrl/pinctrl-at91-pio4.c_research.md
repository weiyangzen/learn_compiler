# Research: sources/linux/drivers/pinctrl/pinctrl-at91-pio4.c

## Purpose

`pinctrl-at91-pio4.c` implements the Atmel/Microchip PIO4 pinctrl plus GPIO controller used by SAMA5D2 and later variants. It provides one group per pin, generic and custom pinconf parsing, mux selection from DT `pinmux` cells, GPIO operations, per-bank chained IRQ handling, and suspend/resume state preservation.

## Important APIs and Data Structures

- Register macros describe PIO4 bank registers and per-pin `CFGR` fields selected through `MSKR`.
- `struct atmel_pioctrl_data` captures SoC-specific bank count, last-bank pin count, and slew-rate support.
- `struct atmel_pioctrl` stores MMIO base, clock, generated pins/groups, gpiochip, irq domain, bank IRQs, wake-source masks, PM backups, and slew-rate capability.
- `atmel_custom_bindings[]` adds `atmel,drive-strength` as a custom pinconf parameter.
- `atmel_pctlops`, `atmel_pmxops`, and `atmel_confops` provide pinctrl, pinmux, and pinconf operations.
- `atmel_gpio_irq_chip` and `atmel_gpio_chip` implement GPIO IRQ and line operations.

## Control Flow

Probe reads compatible match data, computes total pins from bank count and last-bank count, maps registers, enables the clock, allocates one `struct atmel_pin` and group per pin, installs gpiochip metadata, gets one IRQ per bank, creates a linear IRQ domain for all GPIO lines, registers each child IRQ, registers pinctrl, adds the gpiochip, and connects the pin range.

DT parsing first tries to parse the referenced node directly, then child nodes. Each `pinmux` cell is split into pin, function, and ioset fields. The parser records mux/function/device metadata in `struct atmel_pin`, adds a mux map, and adds optional config maps parsed by `pinconf_generic_parse_dt_config()`. Mux application reads the pin's selected `CFGR`, changes function bits, and writes it back. Pinconf group set/get selects the pin through `MSKR`, updates bias, open-drain, debounce, output level, slew-rate, Schmitt, and drive-strength fields, then writes `CFGR`.

GPIO IRQ handling uses one chained parent IRQ per bank. The handler reads `ISR`, masks with `IMR`, and dispatches mapped child IRQs. Suspend saves interrupt masks, output data, and every pin's `CFGR`, disables non-wakeup interrupts, and resume restores them.

## Dependencies

The driver depends on OF bindings (`dt-bindings/pinctrl/at91.h`), platform resources, clocks, MMIO, gpiolib, irqdomain, pinctrl/pinmux/pinconf, generic pinconf parsing, and `pinctrl-utils.h`.

## Integration Points

It binds `atmel,sama5d2-pinctrl`, `microchip,sama7d65-pinctrl`, and `microchip,sama7g5-pinctrl` through a built-in platform driver. It provides GPIO and IRQ services from the same hardware block and accepts DT `pinmux` plus generic pinconf properties.

## Risks

- `atmel_conf_pin_config_set()` and get call group helpers with `grp->pin` as the group selector; because groups are one-to-one with pin numbers this works only while that invariant holds.
- `atmel_gpio_set_multiple()` shifts caller-provided `mask` and `bits` in place for some word-size cases, which is unusual for gpiolib callbacks.
- `PIN_CONFIG_INPUT_SCHMITT_ENABLE` uses inverted hardware semantics: argument zero sets the mask and nonzero clears it.
- Per-pin `CFGR` access depends on writing `MSKR` followed by a memory barrier; missing that sequence elsewhere would access the wrong selected pin.

## Test/Build Signals

Build signals require clock, GPIO, IRQ, OF, and pinctrl support. Runtime signals include successful built-in probe, one IRQ per bank, valid DT `pinmux` state application, GPIO get/set/multiple behavior across bank boundaries, child IRQ delivery, and full pin state restoration after suspend/resume.
