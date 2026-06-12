# Research: sources/linux/drivers/pinctrl/nomadik/pinctrl-abx500.c

## Purpose

This file is the common ABx500 family GPIO and pinctrl driver. It registers a `gpio_chip`, registers a pinctrl device, handles mux selection through AB8500 GPIOSEL/ALTFUN registers, parses DT pinctrl states, applies limited generic pin configuration, and maps selected GPIOs to parent MFD IRQs.

## Important APIs/data structures

- `struct abx500_pinctrl` stores device state, the pinctrl device, selected SoC data, gpiochip, AB8500 parent, and IRQ cluster data.
- GPIO register constants define SEL, DIR, OUT, PUD, IN, and ALTFUN offsets in the AB8500 MISC bank.
- `abx500_gpio_get_bit()` and `abx500_gpio_set_bits()` are the low-level MFD register access helpers.
- `abx500gpio_chip` supplies GPIO callbacks for direction, get/set, request/free, IRQ mapping, and debug output.
- `abx500_set_mode()` is the central mux routine translating `ABX500_DEFAULT`, `ABX500_ALT_A`, `ABX500_ALT_B`, and `ABX500_ALT_C` into GPIOSEL/ALTFUN writes.
- `abx500_pinmux_ops`, `abx500_pinctrl_ops`, and `abx500_pinconf_ops` expose Linux pinctrl operations.
- `abx500_gpio_probe()` selects AB8500 or AB8505 SoC data and registers both GPIO and pinctrl.

## Control flow

Probe requires an OF node, allocates private state, copies the static gpiochip template, gets the parent AB8500 MFD state, and selects SoC data from `device_get_match_data()`. It computes `ngpio` from SoC pin ranges, registers the gpiochip, registers pinctrl with the SoC pin descriptors, adds GPIO pin ranges, and stores driver data. Mux selection receives a function and group selector, fetches the group's altsetting, and applies it to each pin with `abx500_set_mode()`. GPIO requests find the matching SoC range and use that range's `altfunc` to enable GPIO mode.

DT parsing walks child nodes. A `function` plus `groups` property emits mux maps; generic pin config plus `pins` emits per-pin config maps after translating names like `GPIO13` to the descriptor name.

## Dependencies

The driver depends on the ABx500/AB8500 MFD register APIs and parent IRQ domain, Linux GPIO, pinctrl, pinmux, generic pinconf, OF, pinctrl-utils, and debugfs seq support. It depends on chip data providers from `pinctrl-ab8500.c` and/or `pinctrl-ab8505.c`.

## Integration points

OF compatibles `stericsson,ab8500-gpio` and `stericsson,ab8505-gpio` select chip data. The driver integrates with gpiolib through `gpiochip_add_data()`, with pinctrl through `devm_pinctrl_register()`, with DT through `function/groups/pins` properties, and with interrupts through `irq_create_mapping()` on the parent AB8500 domain.

## Risks

GPIO numbers are one-based in hardware but gpiochip offsets are zero-based, so many paths subtract or add one. `abx500_gpio_set()` passes the raw offset while other paths adjust offsets, making offset handling a sensitive area. `abx500_set_mode()` has complex special cases for chips with and without ALTFUN bits; table errors can select wrong functions. `PIN_CONFIG_BIAS_PULL_UP` does not program a pull-up value and effectively only sets input. `abx500_pin_config_get()` is unimplemented. The Alt C case writes `af.alt_bit2` twice, which may be intentional for encodings or a bug if bit1 should also be touched.

## Test/build signals

Build signals include successful linkage against enabled AB8500/AB8505 init functions or stubs and ABx500 MFD APIs. Runtime signals include gpiochip and pinctrl registration messages, valid pin ranges, correct mux register writes for default/Alt A/B/C groups, successful GPIO input/output and pull-down config operations, DT map parsing for mux and pin config nodes, and correct IRQ mappings for each chip's cluster table.
