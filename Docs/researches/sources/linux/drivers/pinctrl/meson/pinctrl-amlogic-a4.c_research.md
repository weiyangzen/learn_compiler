# Research: sources/linux/drivers/pinctrl/meson/pinctrl-amlogic-a4.c

## Purpose

This file implements a data-driven Amlogic pinctrl and GPIO driver for A4-style SoCs and compatible S6/S7 variants. Unlike older Meson drivers with large static C pin tables, it parses GPIO banks, functions, groups, pins, mux values, and pin configurations from device tree, then registers pinctrl and gpiolib interfaces.

## Important APIs/Data Structures

- `struct aml_pinctrl`: top-level driver state with banks, functions, groups, counts, pinctrl device, and optional SoC private data.
- `struct aml_gpio_bank`: per-bank GPIO chip and regmap handles for mux, GPIO, and drive-strength registers.
- `struct aml_pmx_func` and `struct aml_pctl_group`: parsed function/group model exposed to pinctrl.
- `struct aml_pio_control`: per-bank register and bit offsets for pull, direction, output, input, and drive-strength fields.
- `struct multi_mux` and `struct aml_pctl_data`: describe S6/S7 cases where pins in one bank use mux registers from another bank.
- `aml_pmx_ops`, `aml_pinconf_ops`, and `aml_pctrl_ops`: pinmux, pinconf, and pinctrl operation tables.
- `aml_pctl_probe_dt()` and `aml_pctl_probe()`: parse DT, register pinctrl, then add GPIO chips.

## Control Flow

Probe allocates a pinctrl descriptor and `aml_pinctrl`, counts DT children into GPIO banks and function groups, allocates arrays, reads optional match data, counts pins from `gpio-ranges`, maps bank register resources, creates pin descriptors, and parses function child nodes with `pinconf_generic_parse_dt_pinmux()`. It then registers the pinctrl device and adds one GPIO chip per bank. Runtime mux selection iterates all pins in a group and writes 4-bit mux fields through regmap, with special redirection for `multi_mux` ranges. Pinconf get/set calculates register and bit positions per pin, handles bias, drive strength in microamps, output enable, and output level. GPIO callbacks manipulate direction, output, and input registers through bank-local regmaps.

## Dependencies

- Linux platform, OF, OF address, GPIO, pinctrl, pinmux, generic pinconf, regmap-mmio, seq_file, and devm APIs.
- `dt-bindings/pinctrl/amlogic,pinctrl.h` for bank IDs such as `AMLOGIC_GPIO_CC`, `AMLOGIC_GPIO_X`, `AMLOGIC_GPIO_TEST_N`, and `AMLOGIC_GPIO_ANALOG`.
- Local pinctrl internals `../core.h`, `../pinctrl-utils.h`, and `../pinconf.h`.
- Kconfig selects `PINMUX`, `PINCONF`, `GENERIC_PINCONF`, `GPIOLIB`, and `REGMAP_MMIO`.

## Integration Points

- OF compatibles: `"amlogic,pinctrl-a4"`, `"amlogic,pinctrl-s7"`, and `"amlogic,pinctrl-s6"`.
- Device tree child nodes with `gpio-controller` define banks; other child nodes define functions and nested groups.
- Bank nodes must provide `gpio-ranges` and named `reg` resources such as `"mux"`, `"gpio"`, and optionally `"ds"`.
- Pinctrl maps use child group node names and parent function node names; optional generic pinconf properties are attached to the same group.
- Each bank registers as an independent `gpio_chip` labeled from `aml_bank_name`.

## Risks

- Several paths assume `pinctrl_find_gpio_range_from_pin()` returns a valid range; malformed DT pin numbers can lead to null-range failures.
- `aml_pmx_set_mux()` ignores return values from `aml_pctl_set_function()`, so a failed mux write may still report success.
- `aml_pinconf_group_set()` ignores per-pin errors from `aml_pinconf_set()`.
- If `"ds"` resources are absent, `reg_ds` falls back to `reg_gpio`; that may be correct for some layouts but dangerous if drive-strength fields are truly unavailable.
- `multi_mux` handling stores only one redirected range per bank via `bank->p_mux`, so future SoCs with multiple subordinate ranges in the same bank would need extension.
- Pin numbering uses `(bank_id << 8) + offset`, so DTS pin IDs must follow that global encoding exactly.

## Test/Build Signals

- Build via `CONFIG_PINCTRL_AMLOGIC_A4`.
- Probe should report at least one GPIO bank, successful regmap creation for required resources, successful pinctrl registration, and successful `gpiochip_add_data()` for every bank.
- DTS tests should cover normal mux banks, S6/S7 `multi_mux` redirected pins, bias pull-up/down/disable, drive-strength microamp values, GPIO direction/output/input, missing optional `"ds"` resource behavior, and invalid `pinmux` entries.
