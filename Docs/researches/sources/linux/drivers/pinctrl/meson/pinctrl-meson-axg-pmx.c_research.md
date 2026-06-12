# Research: sources/linux/drivers/pinctrl/meson/pinctrl-meson-axg-pmx.c

## Purpose

`pinctrl-meson-axg-pmx.c` implements the second-generation Meson AXG pinmux operations. It provides reusable pinmux callbacks for Meson AXG and later controllers where every pin has a continuous 4-bit mux field and function value zero selects GPIO mode.

## Important APIs and data structures

- `meson_axg_pmx_ops` is the exported `struct pinmux_ops` used by AXG-style SoC data files.
- `meson_axg_pmx_get_bank()` finds the `struct meson_pmx_bank` covering a pin by scanning `pc->data->pmx_data`.
- `meson_pmx_calc_reg_and_offset()` computes the mux register index and bit offset for a pin inside its bank.
- `meson_axg_pmx_update_function()` writes a 4-bit mux value to `pc->reg_mux` with `regmap_update_bits()`.
- `meson_axg_pmx_set_mux()` applies a selected function/group by updating every pin in the group.
- `meson_axg_pmx_request_gpio()` switches a requested GPIO line back to mux function zero.

## Control flow

When pinctrl core calls `.set_mux`, the helper obtains the selected `meson_pmx_func` and `meson_pmx_group` from the registered `meson_pinctrl_data`. The group data is interpreted as `struct meson_pmx_axg_data`, whose `func` field is the hardware mux value. For each pin in the group, the helper locates the mux bank, calculates the 4-bit field position from bank `first`, `reg`, and `offset`, and updates the mux regmap.

When GPIO mode is requested through `.gpio_request_enable`, the helper updates the same field with function value zero. Function enumeration and group lookup are delegated to shared helpers `meson_pmx_get_funcs_count`, `meson_pmx_get_func_name`, and `meson_pmx_get_groups`.

## Dependencies

The file depends on Linux device, regmap, pinctrl, and pinmux APIs. It includes `pinctrl-meson.h` for `struct meson_pinctrl`, function/group tables, and shared lookup helpers, and `pinctrl-meson-axg-pmx.h` for AXG mux bank/group data definitions. SoC files must provide valid `.pmx_data` of type `struct meson_axg_pmx_data`.

## Integration points

AXG-style SoC data files integrate by setting `.pmx_ops = &meson_axg_pmx_ops`, by using `GROUP(..., func)` so each group carries `struct meson_pmx_axg_data`, and by supplying a `BANK_PMX()` table through `.pmx_data`. The helper writes `pc->reg_mux`, so it depends on the common Meson probe having mapped the mux regmap correctly.

## Risks

- The group `data` pointer is cast to `struct meson_pmx_axg_data` without validation; SoC tables must use the matching AXG macros.
- Bank lookup is linear and returns `-EINVAL` if a pin is outside all mux banks. A missing `BANK_PMX()` range breaks muxing for otherwise registered pins.
- Register calculation assumes exactly 4 bits per pin and does not support sparse fields inside a bank.
- `regmap_update_bits(pc->reg_mux, reg << 2, ...)` assumes the bank `reg` values are word indexes, not byte offsets.
- Function values are masked with `func & 0xf`; values beyond 15 would be truncated rather than rejected.

## Test/build signals

Build validation requires this object to export `meson_axg_pmx_ops` for AXG-style SoC drivers. Runtime signals include successful function selection on multiple pins in the same group, GPIO requests clearing mux fields to zero, and no `-EINVAL` from bank lookup for any registered group pin. Register tracing or hardware readback should show 4-bit mux fields changing at the expected word-offset-derived addresses.
