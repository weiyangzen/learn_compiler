# Research: sources/linux/drivers/pinctrl/nuvoton/pinctrl-npcm7xx.c

## Purpose

This file implements the combined pinctrl, pinmux, pin configuration, GPIO, and GPIO interrupt driver for Nuvoton NPCM7xx BMC SoCs, matched by the `nuvoton,npcm750-pinctrl` compatible string. It exposes fixed NPCM7xx pin groups and functions to the Linux pinctrl core, programs multifunction selection bits in the global control register block, and registers one GPIO chip per GPIO bank discovered from firmware child nodes.

The driver is platform-specific and register-table driven. It knows the NPCM7xx GCR register offsets, the per-bank GPIO register layout, the valid pin groups/functions, pin-level mux alternatives, and per-pin capability flags for slew rate and drive strength.

## Important APIs/Data Structures

The main device state is `struct npcm7xx_pinctrl`, which stores the pinctrl device, device pointer, eight possible `struct npcm7xx_gpio` banks, a GCR `regmap`, and the discovered bank count. Each `struct npcm7xx_gpio` wraps `struct gpio_generic_chip`, the bank MMIO base, IRQ metadata, pin range metadata, and saved generic GPIO callbacks so the driver can interpose pinctrl coordination before delegating to gpio-mmio behavior.

Pinmux data is encoded through static pin arrays, `npcm7xx_groups`, `npcm7xx_funcs`, `struct npcm7xx_pincfg pincfg[]`, and `npcm7xx_pins`. `NPCM7XX_PINCFG` maps each pin to up to three alternate functions and GCR bit locations. Capability flags in `pincfg[]` describe drive-strength and slew-rate support.

The driver registers `npcm7xx_pinctrl_ops`, `npcm7xx_pinmux_ops`, and `npcm7xx_pinconf_ops`. GPIO IRQs use immutable `npcmgpio_irqchip` plus `GPIOCHIP_IRQ_RESOURCE_HELPERS`.

## Control Flow

`npcm7xx_pinctrl_probe()` allocates driver state, locates the GCR syscon with `syscon_regmap_lookup_by_compatible("nuvoton,npcm750-gcr")`, parses GPIO child nodes in `npcm7xx_gpio_of()`, registers the pinctrl descriptor, then registers each GPIO bank through `npcm7xx_gpio_register()`.

GPIO child parsing maps each bank with `fwnode_iomap()`, initializes a `gpio_generic_chip`, reads `gpio-ranges`, retrieves the parent IRQ, sets chip fields, replaces selected generic callbacks with wrappers, and records bank metadata. GPIO registration wires each bank's `gpio_irq_chip` to the shared chained handler, adds the chip with `devm_gpiochip_add_data()`, and then adds a pin range with `gpiochip_add_pin_range()`.

Pinmux selection flows through `npcm7xx_pinmux_set_mux()`, which calls `npcm7xx_setfunc()`. That helper iterates all pins in the selected group and updates only the GCR bits whose configured function matches the requested mode, clearing conflicting mux bits as needed. GPIO requests use the same helper with `fn_gpio`.

Pin configuration reads and writes per-bank GPIO registers for bias, input/output enable, output type, debounce, drive strength, and slew rate. Slew can be either per-bank `OSRC` or LPC-specific `SRCNT_ESPI` in GCR. IRQ setup programs polarity, edge/both-edge, and event-type registers before dispatching child IRQs from active `EVST & EVEN` bits.

## Dependencies

The file depends on Linux pinctrl, pinmux, pinconf, GPIO, gpio-mmio, IRQ, platform device, firmware node, syscon, and regmap APIs. It assumes the firmware provides GPIO child nodes with MMIO resources, `gpio-ranges`, and IRQs. It also assumes an NPCM750 GCR syscon compatible is present for mux control.

## Integration Points

Device tree integration is through the parent `nuvoton,npcm750-pinctrl` node and its GPIO child nodes. Pinctrl consumers select functions/groups by the static names in `npcm7xx_funcs` and `npcm7xx_groups`. GPIO consumers use registered GPIO chips and the pin ranges that tie bank-local GPIO lines back to pinctrl pin numbers. Interrupt consumers use the GPIO IRQ domain created by gpiolib from the configured parent interrupts.

The driver registers at `arch_initcall`, so it is intended to be available early enough for platform devices that need pinmux or GPIO setup during boot.

## Risks

The driver indexes `pincfg[pin]` directly, so pin numbers from group tables and GPIO offsets must stay within the table's valid range. Mux correctness relies on table accuracy: a wrong register, bit, or function enum silently programs the wrong GCR bit. GPIO-bank discovery assumes no more than `NPCM7XX_GPIO_BANK_NUM` banks but does not visibly enforce the upper bound inside the child iteration.

The IRQ path writes event status and event enable registers directly; incorrect polarity/type setup can produce missed or repeated interrupts. `npcm7xx_config_get()` treats false boolean states as `-EINVAL`, which is normal for this style of generic pinconf query but can surprise callers expecting an encoded zero-valued config. Cleanup mixes devm-managed GPIO registration with explicit `gpiochip_remove()` on some failure paths.

## Test/Build Signals

Build coverage requires the NPCM7xx pinctrl driver configuration in the surrounding kernel build, plus gpiolib, pinctrl, regmap, and syscon support. Useful runtime signals are successful probe logging, pinctrl debugfs showing the `npcm7xx-pinctrl` pins/groups/functions, GPIO chip registration for each firmware child, and working GPIO IRQ delivery through `generic_handle_domain_irq()`. Hardware or emulator validation should exercise mux changes, GPIO direction changes, pull/open-drain/debounce settings, drive-strength/slew settings on supported pins, and all IRQ trigger types.
