# Research: sources/linux/drivers/pinctrl/nuvoton/pinctrl-npcm8xx.c

## Purpose

This file implements the combined pinctrl, pinmux, pin configuration, GPIO, debounce, and GPIO interrupt driver for Nuvoton NPCM8xx BMC SoCs, matched by `nuvoton,npcm845-pinctrl`. It is structurally similar to the NPCM7xx driver but has NPCM8xx-specific GCR offsets, larger pin/function tables, additional mux alternatives, and enhanced debounce timing registers.

The driver owns the static description of NPCM8xx pins, groups, functions, per-pin mux bit mappings, drive capabilities, and the register-level behavior needed to bridge Linux pinctrl/gpiolib calls to the SoC hardware.

## Important APIs/Data Structures

The top-level state is `struct npcm8xx_pinctrl`, containing the pinctrl device, the device, up to eight GPIO banks, a GCR regmap, and the bank count. `struct npcm8xx_gpio` embeds a `gpio_generic_chip`, the MMIO base, saved generic callbacks, parent IRQ, a per-bank `irq_chip` copy, pin range metadata, and `struct debounce_time`.

`struct debounce_time` tracks up to four programmed debounce timing slots per bank. This mirrors hardware limits exposed by `NPCM8XX_DEBOUNCE_MAX` and the `DBNCS`/`DBNCP` register family.

Static pinctrl data is held in `npcm8xx_pingroups`, `npcm8xx_funcs`, `npcm8xx_pins`, and `struct npcm8xx_pincfg pincfg[]`. The `NPCM8XX_PINCFG` macro maps each pin to as many as five mux functions and GCR register bits. The file registers `npcm8xx_pinctrl_ops`, `npcm8xx_pinmux_ops`, `npcm8xx_pinconf_ops`, and an immutable GPIO IRQ chip named `NPCM8XX-GPIO-IRQ`.

## Control Flow

`npcm8xx_pinctrl_probe()` allocates state, obtains the GCR regmap from the device-tree phandle property `nuvoton,sysgcr`, calls `npcm8xx_gpio_fw()` to parse GPIO child nodes, registers the pinctrl descriptor, and registers GPIO banks with `npcm8xx_gpio_register()`.

GPIO child parsing maps each bank with `fwnode_iomap()`, initializes gpio-mmio through `gpio_generic_chip_init()`, reads `gpio-ranges`, retrieves the parent IRQ, assigns a bank-local copy of `npcmgpio_irqchip`, sets gpiolib fields, resets debounce slot tracking, and installs `npcmgpio_add_pin_ranges()` as the pin range callback. GPIO registration wires each bank's parent IRQ and chained handler, then uses `devm_gpiochip_add_data()`.

Mux programming flows from `npcm8xx_pinmux_set_mux()` to `npcm8xx_setfunc()`, which walks group pins and updates matching GCR mux bits. GPIO requests normally force `fn_gpio`, but selected pins in the 183-189 range and pins 35/36 use their first configured function instead, reflecting hardware special cases.

Pin configuration handles bias, input enable, output level, push-pull/open-drain, debounce, slew, and drive strength. Debounce writes are routed through `npcm_set_debounce()`, which converts the generic pinconf argument from microseconds to nanoseconds and then allocates or reuses one of four hardware debounce timing slots. IRQ handling reads `EVST` and `EVEN`, dispatches set bits via the GPIO IRQ domain, and programs edge/level/polarity in `npcmgpio_set_irq_type()`.

## Dependencies

The driver depends on Linux pinctrl, pinmux, pinconf, gpiolib, gpio-mmio, firmware node iteration, IRQ, platform device, syscon, and regmap APIs. It requires firmware child GPIO nodes with mapped register resources, `gpio-ranges`, and IRQs. It also requires a `nuvoton,sysgcr` phandle that resolves to the global control register regmap.

## Integration Points

The platform driver binds to `nuvoton,npcm845-pinctrl` and registers at `arch_initcall`. Pinctrl clients consume the static function and group names in the file. GPIO consumers see one gpiolib chip per firmware child. Pin ranges connect the child GPIO chips to pinctrl pins through each child's `gpio-ranges` property.

The driver integrates GPIO IRQs through gpiolib's nested IRQ-domain support and chained parent handlers. Generic pinconf consumers use standard properties for bias, input/output enable, open drain, debounce, slew rate, and drive strength, subject to per-pin capability flags.

## Risks

Debounce timing is constrained to four distinct timing values per bank; a fifth distinct value returns `-ENOTSUPP`. The `DBNCS_offset` calculation uses `NPCM8XX_GP_N_DBNCS0 + (gpio / 4)`, so the register/bit mapping must match hardware exactly. Mux and drive behavior are table-sensitive, and direct `pincfg[pin]` indexing requires all pin IDs from tables and firmware ranges to be valid.

`npcm8xx_pinctrl_probe()` logs a GPIO registration error but returns zero after `npcm8xx_gpio_register()` fails, which may allow a partially initialized pinctrl device with missing GPIO chips. IRQ mask/unmask do not call `gpiochip_disable_irq()`/`gpiochip_enable_irq()` directly in this version, relying on the configured immutable irqchip helpers and register writes. The special-case GPIO request behavior for selected pins is another area where table or hardware changes can create regressions.

## Test/Build Signals

Build signals include successful compilation with pinctrl, gpiolib, gpio-mmio, regmap, syscon, and NPCM8xx platform configuration enabled. Runtime signals include a successful `npcm8xx-pinctrl` probe, one GPIO chip per child node, correct pin ranges, and working IRQ dispatch through the parent interrupts. Hardware validation should include alternate-function muxing, GPIO request/free, input and output direction, pull settings, open drain, drive strength, slew rate, debounce values including exhaustion of the four timing slots, and edge/level interrupt triggers.
