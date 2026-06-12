# Research: sources/linux/drivers/pinctrl/pinctrl-pistachio.c

## Purpose

`pinctrl-pistachio.c` implements pinctrl, pinmux, pinconf, GPIO, and GPIO interrupt support for the Imagination Pistachio SoC system pin controller. It exposes 90 multi-function IO pins plus several fixed/control pins, registers one pinctrl provider, and registers six GPIO banks as child GPIO chips based on firmware child nodes.

The driver is highly table-driven. It maps functions such as SPI, SD host, I2C, I2S, UART, SPDIF, Ethernet, MIPS trace/debug, DMA request, and PLL lock outputs onto named MFIO groups. Some functions also need a scenario selector register to disambiguate which physical group is being used.

## Important APIs/Data Structures

- `struct pistachio_function` maps a function name to group names and, optionally, a scenario table plus scenario register field.
- `struct pistachio_pin_group` maps a group to one pin and up to three mux options, plus mux register/shift/mask metadata when the pin is programmable.
- `struct pistachio_gpio_bank` stores bank-local base address, global pin base, pin count, `gpio_chip`, and a backpointer to the pinctrl state.
- `struct pistachio_pinctrl` is runtime state containing the MMIO base, pinctrl device, static pin/function/group tables, and GPIO bank array.
- `pistachio_pins[]`, `pistachio_functions[]`, and `pistachio_groups[]` are the static hardware description tables.
- `gpio_mask_writel()` implements the hardware's write-enable convention, where bit `16 + X` enables writing bit `X`.
- `pistachio_pinconf_ops`, `pistachio_pinmux_ops`, and `pistachio_pinctrl_ops` expose pinctrl behavior; `pistachio_gpio_irq_chip` exposes GPIO IRQ behavior.

## Control Flow

Probe in `pistachio_pinctrl_probe()` allocates runtime state, maps the controller register block, assigns static table pointers, registers the pinctrl device, and then calls `pistachio_gpio_register()` to create GPIO chips for all banks.

`pistachio_gpio_register()` iterates over the six static banks. For each bank it looks up a child firmware node named `gpio0` through `gpio5`, verifies `gpio-controller`, obtains that child's IRQ, fills bank metadata, configures a GPIO IRQ domain, adds the GPIO chip, and adds a pin range linking the GPIO chip to the parent pinctrl provider. On failure it removes previously added GPIO chips.

Pinctrl group and function callbacks are straightforward table accessors. `pistachio_pinmux_enable()` performs the real mux work. If the target group has a programmable mux register, it finds the requested function in the group's `mux_option[]`, updates the mux field, and then, for functions with scenario metadata, writes the matching scenario index to the scenario selector field. After muxing, it finds any GPIO range for the pin and disables GPIO mode so the peripheral function owns the pad.

Pinconf get/set supports Schmitt input enable, high-impedance/pull-up/pull-down/bus-hold bias modes, slew rate, and drive strength. Pull and drive fields are two-bit packed fields indexed by pin; Schmitt and slew are one bit per pin. Drive strength maps generic milliamp values 2, 4, 8, and 12 to hardware encodings and rejects other values.

GPIO callbacks use bank-local registers under `GPIO_BANK_BASE(bank)`. Direction input clears output-enable and enables GPIO mode; direction output writes the value, sets output-enable, and enables GPIO mode. `pistachio_gpio_get()` reads the output register for output pins and the input register for input pins.

GPIO IRQ setup supports rising, falling, both-edge, level-high, and level-low triggers by programming input polarity, interrupt type, and dual-edge bits. The chained handler masks pending status with interrupt enable, then dispatches each pending bit to the GPIO IRQ domain.

## Dependencies

The driver depends on Linux GPIO, IRQ, IO, pinctrl, pinmux, pinconf, platform-device, firmware property, seq_file, and slab APIs. It uses `pinctrl-utils.h` for device-tree map cleanup. Hardware is accessed with direct MMIO `readl()`/`writel()`, not regmap.

The firmware description must provide the main `"img,pistachio-system-pinctrl"` node and child nodes named `gpio0` through `gpio5`, each with `gpio-controller` and an IRQ resource.

## Integration Points

The pinctrl core consumes the static descriptor `pistachio_pinctrl_desc`. Device-tree pinctrl states select groups and functions by the names in `pistachio_functions[]` and `pistachio_groups[]`. Gpiolib receives one GPIO chip per MFIO bank; each chip is given a pin range back to the parent pinctrl device so mux code can disable GPIO mode when a peripheral takes ownership.

IRQ integration is per-bank: each child GPIO node supplies one parent interrupt, and the bank's `gpio_irq_chip` installs `pistachio_gpio_irq_handler()` as the chained parent handler. Debug output uses `irq_print_chip` to display `GPIO<bank>`.

## Risks

- `pistachio_pinmux_enable()` only writes mux registers when `pg->mux_reg > 0`; groups with `mux_reg == -1` are treated as fixed-function and do not validate that the requested function matches their single allowed function.
- Scenario selection relies on the pin group index matching entries in the scenario arrays. Table mistakes can cause `WARN_ON()` and `-EINVAL` during muxing.
- GPIO chips are registered with non-devm `gpiochip_add_data()` and cleaned up manually only on probe failure. There is no explicit remove path because the driver is registered at `arch_initcall()` and is effectively built-in oriented.
- Direct read/modify/write operations on mux and pinconf registers have no locking in this driver. Concurrent pinctrl operations could race on shared registers.
- The GPIO register write-enable convention in `gpio_mask_writel()` is easy to misuse; direct writes to GPIO bit registers outside that helper would likely corrupt unrelated bits.

## Test/Build Signals

Build coverage requires pinctrl, gpiolib, IRQ, firmware property, and platform support. Compile errors are most likely around pinctrl utility API changes, gpiochip IRQ API changes, or table initializer mismatches.

Runtime tests should verify pinctrl probe, all six GPIO child nodes, GPIO range registration, representative mux selections across `PADS_FUNCTION_SELECT0/1/2`, scenario-select functions such as `spdif_in` and MIPS trace inputs, pinconf read/write for bias and drive strength, GPIO direction/value paths, and GPIO IRQ handling for edge and level modes. A useful smoke signal is that selecting a peripheral function disables GPIO mode for that pin through the registered GPIO range.
