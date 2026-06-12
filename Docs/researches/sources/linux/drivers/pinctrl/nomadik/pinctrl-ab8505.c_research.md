# Research: sources/linux/drivers/pinctrl/nomadik/pinctrl-ab8505.c

## Purpose

This file provides AB8505-specific data for the shared ABx500 pinctrl/GPIO driver. It defines the sparse AB8505 GPIO/pin map, mux groups and functions, nonuniform alternate-function encodings, and interrupt-capable GPIO clusters, then exposes the data through `abx500_pinctrl_ab8505_init()`.

## Important APIs/data structures

- `AB8505_PIN_*` macros define sparse GPIO-backed pin numbers up to GPIO53.
- `ab8505_pins[]` lists pin descriptors with GPIO/ball names.
- `ab8505_pinranges[]` maps valid GPIO spans to the altsetting needed to select GPIO.
- `ab8505_groups[]` describes default, Alt A, Alt B, and Alt C groups, including sysclkreq, GPIO, PWM, ADI2, modem I2C, reset/service, PDM, UART data, vibration PWM, and USB VDAT groups.
- `ab8505_functions[]` maps function names to groups. It contains two `FUNCTION(extvibra)` entries, which makes `extvibra` appear twice in the function list.
- `ab8505_alternate_functions[]` maps GPIO numbers to GPIOSEL/ALTFUN control bits and encoding values.
- `ab8505_gpio_irq_cluster[]` describes interrupt-capable GPIO clusters.
- `ab8505_soc` packages the data for the common ABx500 driver.

## Control flow

The common ABx500 probe calls `abx500_pinctrl_ab8505_init()` for `stericsson,ab8505-gpio`. This file returns the static `ab8505_soc`; the common driver then registers a gpiochip and pinctrl device using this data. Mux requests select a group from `ab8505_groups[]` and apply the group's `altsetting` to every listed pin via the shared `abx500_set_mode()` logic.

## Dependencies

The file depends on Linux pinctrl descriptors, AB8500/AB9540 interrupt constants from the AB8500 MFD header, and `pinctrl-abx500.h`. It is compiled when `CONFIG_PINCTRL_AB8505` is enabled.

## Integration points

DT states reference these group names through `groups` and function names through `function`; the common ABx500 DT parser translates those to mux maps. GPIO users interact through ranges registered by the common probe. Interrupt mapping integrates with the ABx500 parent IRQ domain using cluster start/end/to-IRQ values.

## Risks

The GPIO map is highly sparse, so off-by-one errors in ranges, descriptors, or alternate-function entries are easy. GPIO50 uses both GPIOSEL and ALTFUN state, unlike many simple Alt A pins. The duplicate `FUNCTION(extvibra)` entry may expose duplicate function selectors with identical groups. Several comments reference absent GPIOs or legacy package names, so the actual tables should be treated as authoritative.

## Test/build signals

Build signals include successful linkage of `abx500_pinctrl_ab8505_init()` and AB9540 interrupt constants. Runtime signals include valid SoC data for AB8505 compatible nodes, expected gpiochip size from GPIO1-GPIO53 including holes, working mux selections for PDM/UART/extvibra/usbvdat groups, correct GPIO mode selection per `ab8505_pinranges[]`, and valid IRQ mapping for GPIO10-11, GPIO13, GPIO40-41, GPIO50, and GPIO52-53.
