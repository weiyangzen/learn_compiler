# Research: sources/linux/drivers/pinctrl/meson/pinctrl-meson-axg-pmx.h

## Purpose

`pinctrl-meson-axg-pmx.h` defines the data structures and table-building macros used by the AXG-generation Meson pinmux helper. It is the contract between SoC-specific pinctrl data files and `pinctrl-meson-axg-pmx.c`.

## Important APIs and data structures

- `struct meson_pmx_bank` describes a contiguous pin range and its mux register start: `name`, `first`, `last`, `reg`, and `offset`.
- `struct meson_axg_pmx_data` wraps an array of mux banks and a bank count for storage in `meson_pinctrl_data.pmx_data`.
- `BANK_PMX(n, f, l, r, o)` builds a `struct meson_pmx_bank` row.
- `struct meson_pmx_axg_data` stores a single hardware mux function value for a group.
- `PMX_DATA(f)` initializes the AXG group data payload.
- `GROUP(grp, f)` builds a `struct meson_pmx_group` using `grp_pins`, pin count, and AXG mux data for function `f`.
- `GPIO_GROUP(gpio)` builds a one-pin GPIO group with mux function zero.
- `extern const struct pinmux_ops meson_axg_pmx_ops` exposes the implementation provided by `pinctrl-meson-axg-pmx.c`.

## Control flow

This header has no runtime control flow by itself. At compile time, SoC files use `GROUP()` and `GPIO_GROUP()` to generate `struct meson_pmx_group` entries. During pinmux operations, `pinctrl-meson-axg-pmx.c` reads the generated group `.data` as `struct meson_pmx_axg_data` and reads the `BANK_PMX()` rows through `struct meson_axg_pmx_data` to compute mux register fields.

## Dependencies

The macros assume the including file has access to `ARRAY_SIZE`, `struct meson_pmx_group`, and `struct pinmux_ops` through surrounding Meson and kernel headers. The `GROUP()` macro also assumes a `grp_pins` array exists for every group name. Consumers depend on the AXG mux helper honoring these exact data layouts.

## Integration points

This header is included by AXG-style SoC files such as the A1, AXG, G12A, C3, and T7 pinctrl data files in this work item. It binds their declarative tables to `meson_axg_pmx_ops` by standardizing group payloads and mux-bank descriptions. Device-tree-visible group names are created from the macro argument with `#grp`.

## Risks

- The header lacks include guards in the listed source; accidental multiple inclusion in one translation unit would rely on external structure.
- `GROUP()` and `GPIO_GROUP()` create compound literals for `.data`; this is appropriate for static table initialization but requires the implementation to treat the payload as read-only AXG data.
- Macro-generated names hide type mistakes until compile time; missing `grp_pins` arrays or duplicate group names are easy to introduce in large SoC tables.
- Function values are not range-checked here. Values must fit the 4-bit hardware field used by the implementation.
- `GPIO_GROUP()` hardcodes mux value zero, matching the AXG hardware rule that zero is GPIO mode.

## Test/build signals

Build signals are the strongest validation: SoC tables using these macros must compile, resolve all `grp_pins` arrays, and link against `meson_axg_pmx_ops`. Runtime validation comes indirectly from AXG-style drivers successfully selecting generated group names and from GPIO requests programming mux value zero. Table review should confirm every `BANK_PMX()` range covers all non-GPIO groups in its SoC file.
