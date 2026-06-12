# Research: sources/linux/drivers/pinctrl/pinctrl-ingenic.c

## Purpose

This file implements the Linux pin controller and GPIO/IRQ support for a wide range of Ingenic MIPS SoCs, from JZ4730/JZ4740-era devices through X1000, X1830, X2000, and X2100 variants. It combines large per-SoC pin group/function tables with common register programming code for pinmux, pin configuration, GPIO direction/value control, and chained GPIO interrupt handling.

The driver is initialized with `subsys_initcall()` through a platform driver named `pinctrl-ingenic`. It binds to `ingenic,*-pinctrl` compatible strings and then probes child GPIO bank nodes whose compatibles match `ingenic,*-gpio`.

## Important APIs and Data Structures

- `enum jz_version` orders the supported SoC families and is used by `is_soc_or_above()` to select register semantics.
- `struct ingenic_chip_info` is the per-SoC descriptor. It records GPIO bank count, register bank stride, SoC version, pin groups, pin functions, pull-up/pull-down capability bitmaps, and optional regmap access tables.
- `struct ingenic_pinctrl` is the controller state registered with the pinctrl core. It owns the regmap, generated pin descriptors, pinctrl device, selected `ingenic_chip_info`, and a GPIO chip pointer.
- `struct ingenic_gpio_chip` wraps one 32-pin GPIO bank, including its parent `ingenic_pinctrl`, `gpio_chip`, parent IRQ, and register base.
- Per-SoC static data dominates the file: arrays of pin numbers, optional per-pin mux mode arrays, `group_desc` tables, `pinfunction` tables, pull capability masks, and `ingenic_chip_info` instances.
- Common pinctrl operation tables are `ingenic_pctlops`, `ingenic_pmxops`, and `ingenic_confops`.
- GPIO interrupt integration is through immutable `ingenic_gpio_irqchip` plus a chained parent handler registered in each child GPIO bank.
- Register helpers include `ingenic_gpio_read_reg()`, `ingenic_gpio_set_bit()`, `ingenic_config_pin()`, shadow register helpers for X1000+ style grouped loads, and JZ4730-specific paired-register helpers.

## Control Flow

Probe starts in `ingenic_pinctrl_probe()`. The matched `ingenic_chip_info` is fetched from the OF match table, MMIO is mapped, and a regmap is created either with an access table or a computed max register. The driver allocates one pin descriptor per bank pin, naming them `PA0`, `PA1`, and so on, then registers a pinctrl device with generic group/function callbacks plus Ingenic-specific mux and config callbacks.

After pinctrl registration, the probe loops over child firmware nodes. Any child matching `ingenic_gpio_of_matches` is passed to `ingenic_gpio_probe()`, which reads the bank index from `reg`, allocates a 32-line `gpio_chip`, assigns a legacy global GPIO base of `bank * 32`, wires value/direction/request/free methods, obtains the parent IRQ, installs the nested `gpio_irq_chip`, and registers the GPIO chip with `devm_gpiochip_add_data()`.

Pinmux selection enters through `ingenic_pinmux_set_mux()`. The selected generic function and group are looked up, and the group's `.data` either encodes one mux mode for all pins or points to a per-pin mode array. Each pin is programmed by `ingenic_pinmux_set_pin_fn()`, which branches by SoC generation: X1000+ uses shadow writes plus a load trigger, JZ4770+ uses `INT`, `MSK`, `PAT1`, and `PAT0`, JZ4740+ uses `FUNC`, `TRIG`, and `SELECT`, and JZ4730 uses paired function registers.

GPIO direction changes enter through `ingenic_pinmux_gpio_set_direction()`. It programs the same generation-specific registers to place the pin in GPIO mode and select input or output. Output value writes use `ingenic_gpio_set_value()` and switch among `PAT0`, `DATA`, or JZ4730 data registers by SoC generation.

Pin configuration uses generic pinconf parameters. `ingenic_pinconf_get()` derives current bias, Schmitt trigger, and slew-rate state using generation-specific registers and the per-SoC pull capability masks. `ingenic_pinconf_set()` first validates all requested parameters, then applies bias, Schmitt, output level, or slew rate through helper routines. Group config simply applies or compares the same pin-level operation across all pins in the group.

GPIO IRQ flow starts at the parent interrupt and runs `ingenic_gpio_irq_handler()`, which reads the appropriate flag register for the SoC generation and dispatches every pending bit via `generic_handle_domain_irq()`. IRQ type programming is handled by `irq_set_type()` and `ingenic_gpio_irq_set_type()`. For pre-X2000 hardware, both-edge interrupts are emulated by alternating the programmed level/edge in `ingenic_gpio_irq_ack()` based on the current pin level.

## Dependencies

The file depends on Linux pinctrl core APIs, generic pinctrl group/function helpers, generic pinconf parsing, pinmux GPIO direction helpers, gpiolib, irqchip/gpio IRQ integration, OF/fwnode probing, platform devices, MMIO regmap, and seq_file debug output.

It includes local pinctrl internals through `core.h`, `pinconf.h`, and `pinmux.h`. Device-tree compatibility strings and Kconfig symbols select which `ingenic_chip_info` entries are live through the `IF_ENABLED()` wrapper and the `enabled_socs` bitmap.

## Integration Points

- Device tree root controller nodes bind through `ingenic_pinctrl_of_matches`, including `ingenic,jz4730-pinctrl`, `ingenic,jz4780-pinctrl`, `ingenic,x1830-pinctrl`, `ingenic,x2000-pinctrl`, and related variants.
- Child GPIO bank nodes bind through `ingenic_gpio_of_matches`; each child must provide `reg` and a parent interrupt.
- Pin states are parsed through `pinconf_generic_dt_node_to_map_all`, so DT consumers use the standard pinctrl map model with the groups and functions registered from per-SoC static tables.
- GPIO consumers use the registered `gpio_chip`; IRQ consumers use the GPIO IRQ domain created by gpiolib.
- Regmap access tables constrain legal MMIO ranges for X1000, X1830, X2000, and X2100-style layouts.

## Risks

- The large static pin tables are easy to corrupt because group names, pin arrays, per-pin mux mode arrays, function group arrays, and capability masks must stay mutually consistent.
- `is_soc_or_above()` depends on both build-time enabled SoC bits and runtime version ordering. A new SoC inserted in the enum or enabled without careful ordering can change register-path selection.
- JZ4730 register handling is special: some function and IRQ controls are two bits per pin split across lower/upper registers. Reusing newer helpers there would program incorrect bits.
- Pre-X2000 both-edge IRQ support is emulated by switching the active trigger during ACK, so fast transitions can be missed compared with true hardware both-edge support.
- X1000+ shadow register writes require an explicit load trigger; missing `*_load()` calls would leave pins unprogrammed.
- `jzpc->gc` stores only one GPIO chip pointer even though multiple banks may be registered. It is used by pinconf output-level handling, so assumptions around global GPIO base and the most recent bank should be treated carefully.
- Pin descriptor names allocated with `kasprintf()` are not devm-managed in this file, so the driver relies on normal lifetime expectations for this built-in/init-time controller path rather than explicit cleanup.

## Test and Build Signals

- The file should build when the relevant Ingenic Kconfig symbols enable at least one supported SoC; disabled match entries intentionally carry `NULL` data through `IF_ENABLED()`.
- Useful compile signals include type checking of the large `group_desc`, `pinfunction`, `regmap_range`, and access-table initializers.
- Runtime probe depends on a valid MMIO resource, an OF compatible with non-NULL match data, child GPIO nodes with `reg`, and a valid parent IRQ.
- Pinmux testing should exercise representative old and new register paths: JZ4730, JZ4740/JZ4770, X1000 shadow loading, X1830 bias registers, and X2000 edge register support.
- GPIO IRQ testing should cover mask/unmask, edge, level, wake forwarding, and both-edge emulation on pre-X2000 hardware.
- Pinconf testing should cover unsupported parameter rejection, pull capability mask enforcement, Schmitt/slew gating to X1830+, and group config mismatch handling.
