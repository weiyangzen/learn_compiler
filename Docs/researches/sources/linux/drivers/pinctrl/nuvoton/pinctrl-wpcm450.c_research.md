# Research: sources/linux/drivers/pinctrl/nuvoton/pinctrl-wpcm450.c

## Purpose

This file implements the Nuvoton WPCM450 pinctrl and GPIO driver, matched by `nuvoton,wpcm450-pinctrl`. It covers pinmux programming through the WPCM450 GCR MFSEL registers, pinconf support for input debounce, GPIO bank registration through gpio-mmio, and GPIO interrupt handling through a central event register block shared by the banks.

Unlike the NPCM7xx/NPCM8xx drivers, WPCM450 has only 128 GPIOs, bank-specific register layouts, and a central GPIO event block. The file explicitly models those bank differences in `wpcm450_banks[]`.

## Important APIs/Data Structures

`struct wpcm450_pinctrl` stores the pinctrl device, syscon regmap, common GPIO MMIO base, eight GPIO wrappers, the `both_edges` emulation bitmap, and a raw spinlock protecting central registers and shared state. `struct wpcm450_gpio` wraps a `gpio_generic_chip`, points back to the parent state, and references a `struct wpcm450_bank`.

`struct wpcm450_bank` describes each bank's GPIO range, register offsets for configuration/data/blink registers, and the mapping between bank-local GPIO offsets and central event bits. This table is the core of bank-specific GPIO behavior.

Static pinmux data is encoded through pin arrays, `wpcm450_groups`, `wpcm450_funcs`, `struct wpcm450_pincfg pincfg[]`, and `wpcm450_pins`. `WPCM450_PINCFG` maps pins to up to two alternate functions and MFSEL bit positions, with optional inverted-bit handling via `INV`.

## Control Flow

`wpcm450_pinctrl_probe()` allocates state, initializes the raw spinlock, obtains the `nuvoton,wpcm450-gcr` syscon regmap, registers the pinctrl descriptor, and then calls `wpcm450_gpio_register()`.

`wpcm450_gpio_register()` maps the platform GPIO resource once, then iterates GPIO child nodes. For each child, it reads the `reg` bank index, validates it, selects the corresponding `wpcm450_bank`, initializes gpio-mmio with the bank's data and direction registers, installs pinconf and pin-range callbacks, configures the `wpcm450_gpio_irqchip`, gathers up to four parent IRQs, and registers the GPIO chip with `devm_gpiochip_add_data()`.

Pinmux selection goes through `wpcm450_pinmux_set_mux()` and `wpcm450_setfunc()`. For each pin in the selected group, `wpcm450_update_mfsel()` writes the relevant MFSEL bit, applying inverted-bit semantics when requested.

Interrupt handling maps a GPIO interrupt request to a central event bit with `wpcm450_gpio_irq_bitnum()`. The chained handler computes pending bits from `GPEVST & GPEVEN`, intersects them with the bits owned by that bank, optionally adjusts emulated both-edge polarity, then dispatches GPIO-domain IRQs. `IRQ_TYPE_EDGE_BOTH` is emulated by toggling event polarity against the currently sampled GPIO level in `wpcm450_gpio_fix_evpol()`.

## Dependencies

The file depends on Linux platform device, OF/fwnode, syscon/regmap, gpiolib, gpio-mmio, IRQ, pinctrl, pinmux, and generic pinconf APIs. It includes pinctrl internals through `../core.h`, and it depends on firmware child nodes that provide bank indexes and parent IRQs. It also requires the parent platform resource to map the shared GPIO register block.

## Integration Points

The platform driver binds to the `nuvoton,wpcm450-pinctrl` node. Pinctrl clients use the static WPCM450 function and group names. GPIO clients use child-node GPIO chips, each connected back to the pinctrl device by `wpcm450_gpio_add_pin_ranges()`.

The GPIO IRQ integration is central-event based rather than per-bank event MMIO. Each child bank can list up to `WPCM450_NUM_GPIO_IRQS` parent IRQs; the driver counts valid parents and lets gpiolib attach the chained handler. Generic pinconf can configure `PIN_CONFIG_INPUT_DEBOUNCE`, and GPIO `set_config` delegates to the same helper.

## Risks

Central event-bit mapping is easy to break: `first_irq_bit`, `num_irqs`, and `first_irq_gpio` must be correct for every bank. `wpcm450_irq_bitnum_to_gpio()` checks `bitnum - first_irq_bit > num_irqs`; because valid indexes normally end at `num_irqs - 1`, this boundary deserves attention if interrupt mapping bugs appear.

Both-edge emulation depends on reading the current GPIO level, changing polarity, and rechecking the level until stable. This reduces race windows but still makes both-edge behavior more complex than native hardware support. The code contains a FIXME noting that `wpcm450_gpio_get()` is a local implementation created for raw-spinlock context and could be revisited now that gpio-mmio locking changed.

Pinmux correctness depends on static tables and inverted-bit annotations. Banks without output registers are flagged `GPIO_GENERIC_NO_OUTPUT`, so consumers must tolerate input-only ranges. The `mben_pins[]` group is empty, which is intentional table data but should be considered when validating group handling.

## Test/Build Signals

Build signals include successful compilation with WPCM450 platform support, pinctrl, gpiolib, gpio-mmio, regmap, and syscon. Runtime signals include successful binding to `nuvoton,wpcm450-pinctrl`, registration of GPIO chips for firmware child banks, visible pinctrl groups/functions, and working GPIO input/output on banks with output support.

Hardware validation should cover MFSEL mux changes, inverted MFSEL bits, input-only banks, debounce get/set for GPIOs 0-15, all supported IRQ types, and especially emulated both-edge IRQs under changing input levels.
