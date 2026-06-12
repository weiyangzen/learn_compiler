# Research: sources/linux/drivers/pinctrl/meson/pinctrl-meson.h

## Purpose

This header defines the shared data contract between Meson SoC pin tables, Meson pinmux implementations, and the common Meson pinctrl probe code.

## Important APIs/Data Structures

- `struct meson_pmx_group` describes a named pin group, its pin array, pin count, and pinmux-generation-specific data pointer.
- `struct meson_pmx_func` describes a named pin function and its supported group names.
- `struct meson_reg_desc` and `enum meson_reg_type` encode per-bank register positions for pull-enable, pull, direction, output, input, and drive-strength state.
- `enum meson_pinconf_drv` names the two-bit drive-strength encoding used by the common pinconf implementation.
- `struct meson_bank` describes a bank's pin range, IRQ range, and register descriptors.
- `struct meson_pinctrl_data` is the SoC descriptor consumed by `meson_pinctrl_probe()`.
- `struct meson_pinctrl` is the runtime object holding regmaps, pinctrl device state, GPIO chip state, and the GPIO fwnode.
- Macros `FUNCTION()`, `BANK_DS()`, `BANK()`, and `MESON_PIN()` reduce boilerplate in SoC table files.

## Control Flow

- SoC files instantiate `struct meson_pinctrl_data` and pass it through OF match data.
- The common probe reads the data object and fills runtime `struct meson_pinctrl`.
- Generation-specific pinmux code reads `meson_pmx_group.data` using its own layout, such as first-generation Meson8 or AXG data.
- Optional parse hooks such as `meson8_aobus_parse_dt_extra()` and `meson_a1_parse_dt_extra()` adjust regmap assignments after common resource parsing.

## Dependencies

- Linux headers for gpiolib, pinctrl, platform devices, regmap, module support, and primitive types.
- Companion implementation in `pinctrl-meson.c`.
- Meson SoC table files and pinmux-generation files that include this header.

## Integration Points

- This header is the ABI-like internal boundary for all Meson pinctrl variants in this subset.
- `pmx_ops` and `pmx_data` let the common core remain independent of pinmux register generation.
- `parse_dt` hooks allow older AO-bank layouts and newer A1/S4-style shared register layouts to reuse the same common parser.
- GPIO and pinctrl registration depend on `num_pins`, `num_groups`, `num_funcs`, and `num_banks` matching the corresponding arrays.

## Risks

- The generic `const void *data` in `meson_pmx_group` is intentionally loose; mismatching it with the selected `pmx_ops` causes invalid casts.
- `BANK()` and `BANK_DS()` encode many positional arguments, making transposition errors easy in SoC files.
- The register stride assumptions in the common core depend on `enum meson_reg_type` ordering and `MESON_NUM_REG`.
- This header does not enforce that function group names correspond to actual group entries.

## Test/Build Signals

- Build signal: all Meson SoC files must compile against these structure definitions and exported helper prototypes.
- Link signal: `meson_pinctrl_probe()`, `meson8_aobus_parse_dt_extra()`, `meson_a1_parse_dt_extra()`, and the exported function-table helpers must resolve from `pinctrl-meson.c`.
- Runtime signal: correct data population yields visible pinctrl groups/functions and a GPIO chip named from `meson_pinctrl_data.name`.
