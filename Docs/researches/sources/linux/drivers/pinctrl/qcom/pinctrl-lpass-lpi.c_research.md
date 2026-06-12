# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-lpass-lpi.c

## Purpose

This file implements the shared LPASS LPI GPIO/pinctrl controller logic used by Qualcomm audio low-power island pin controllers. Unlike the IPQ TLMM files, it is not just a SoC table: it provides pinctrl, pinmux, pinconf, gpiochip, optional debugfs, resource mapping, clock enable, and exported probe/remove helpers for SoC-specific LPASS LPI wrapper drivers.

## Important APIs/Data Structures

- `struct lpi_pinctrl` holds device state: `pinctrl_dev`, `gpio_chip`, `pinctrl_desc`, TLMM and slew MMIO bases, optional `core`/`audio` clocks, a mutex, an `ever_gpio` bitmap used for anti-glitch GPIO muxing, and variant data from `struct lpi_pinctrl_variant_data`.
- `lpi_gpio_read()` and `lpi_gpio_write()` calculate per-pin register addresses either from `LPI_TLMM_REG_OFFSET * pin` or from predefined group `pin_offset` values when the variant sets `LPI_FLAG_USE_PREDEFINED_PIN_OFFSET`.
- `lpi_gpio_pinctrl_ops` uses generic pinctrl helpers for group count/name/pins and generic device-tree pinconf mapping.
- `lpi_gpio_pinmux_ops` exposes function count/name/group lookup and `lpi_gpio_set_mux()`.
- `lpi_gpio_pinconf_ops` implements generic pinconf get/set for bias, bus hold, input enable, output level, drive strength, and slew rate.
- `lpi_gpio_template` defines gpiochip callbacks for direction, get, set, request/free, and optional debugfs display.
- `lpi_pinctrl_probe()` and `lpi_pinctrl_remove()` are exported with `EXPORT_SYMBOL_GPL()` for use by variant drivers.

## Control Flow

`lpi_pinctrl_probe()` allocates state, retrieves variant data from the OF match entry, validates `npins <= MAX_NR_GPIO`, maps TLMM MMIO resource 0, optionally maps slew resource 1, gets optional `core` and `audio` clocks, enables clocks, fills a `pinctrl_desc`, registers the pinctrl device, creates one generic group per pin, and registers a gpiochip. `lpi_gpio_set_mux()` verifies the requested function is valid for the group, optionally prevents first-GPIO-output glitches by mirroring the current input value to the output latch, then writes the mux bits. `lpi_config_set()` parses generic pinconf settings, writes output value before enabling OE, updates pull, drive, and OE bits under lock, and delegates slew writes to `lpi_config_set_slew_rate()`. Removal destroys the mutex, disables clocks, and removes generic groups.

## Dependencies

The file depends on Linux bitfield, clock, GPIO, OF, platform-device, seq_file, and pinctrl/pinconf/pinmux APIs. It includes `../pinctrl-utils.h` and `pinctrl-lpass-lpi.h` for register definitions, variant data, group/function structures, and flags. It requires SoC-specific companion drivers to provide pin descriptors, group tables, function tables, OF match data, and platform resources.

## Integration Points

Variant drivers call `lpi_pinctrl_probe()` from their platform probe and `lpi_pinctrl_remove()` from remove. Device-tree nodes provide MMIO resources and optional `core`/`audio` clocks. Device-tree pinctrl states use generic group names created from pin descriptor names and function names provided by variant data. GPIO consumers use the registered gpiochip, while pinconf consumers use generic properties for bias, drive strength, output level, input enable, and slew rate.

## Risks

The code assumes group indexes correspond to pin indexes in several places, so variant tables must keep `pins[]` and `groups[]` aligned. Drive strength conversion uses `LPI_GPIO_DS_TO_VAL(v)` and expects valid even milliamp values in the hardware-supported range; invalid values are not explicitly range-checked beyond the resulting bitfield write. Slew programming depends on variant flags and `slew_offset`; a wrong flag can map writes to the wrong register block. The anti-glitch path uses `ever_gpio` indexed by group, so `MAX_NR_GPIO` and group count must remain consistent. Clock disable and mutex destruction happen on error and remove, but devm-managed registration means ordering should be reviewed when changing lifecycle code.

## Test/Build Signals

Build signals include successful export of `lpi_pinctrl_probe` and `lpi_pinctrl_remove`, correct compilation with and without `CONFIG_DEBUG_FS`, and no missing generic pinctrl/gpio symbols. Runtime validation should cover probe with and without a separate slew resource, optional clock handling, mux changes for every function in a variant table, bias/drive/output/input pinconf operations, slew-rate writes including invalid values, GPIO get/set/direction behavior, and first-time GPIO output transitions without glitches.
