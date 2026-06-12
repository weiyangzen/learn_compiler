# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt8365.c

## Purpose

`pinctrl-mt8365.c` supplies MT8365-specific data for the older MediaTek pinctrl core in `pinctrl-mtk-common.c`. It describes drive-strength groups, per-pin drive register fields, special pull-up/down encodings, irregular input-enable and Schmitt-trigger mappings, a small MT8365-specific pull register update helper, EINT geometry, and the platform driver for compatible `"mediatek,mt8365-pinctrl"`.

## Important APIs/data structures

- `mt8365_drv_grp[]` defines three drive-current classes used by `mtk_pconf_set_driving()`: 4-16 mA, 2-8 mA, and 2-16 mA encodings.
- `mt8365_pin_drv[]` maps pins 0-144 to drive register offsets, bit positions, and drive group indexes.
- `mt8365_spec_pupd[]` lists pins whose pull configuration uses PUPD/R1/R0 bits in the same register rather than the normal pull-enable/pull-select pair.
- `mt8365_ies_set[]` maps input-enable support by pin range to register offset and bit.
- `mt8365_smt_set[]` maps Schmitt-trigger support by pin or pin group to register offset and bit.
- `mt8365_set_clr_mode()` writes pull-enable and pull-select bits with `regmap_update_bits()` against normal read/write registers, avoiding the older set/clear path for affected MT8365 pins.
- `mt8365_pinctrl_data` aggregates all SoC data for `mtk_pctrl_common_probe()`.
- `mt8365_pctrl_match` and `mtk_pinctrl_driver` bind the OF compatible to this data and reuse `mtk_eint_pm_ops`.

## Control flow

`mtk_pinctrl_init()` registers the platform driver at `arch_initcall`. When the OF compatible matches, `mtk_pctrl_common_probe()` retrieves `mt8365_pinctrl_data` and calls the common initializer. The common layer builds one pin group per pin from `mtk_pins_mt8365`, registers a pinctrl device, registers a GPIO chip, and initializes EINT when `ap_num` is nonzero.

At runtime, generic pinconf requests enter the common parser. Drive-strength requests search `mt8365_pin_drv[]`, convert the requested current through `mt8365_drv_grp[]`, and program the drive register bits. Pull requests first try the special PUPD/R1/R0 table through `mtk_pctrl_spec_pull_set_samereg()`. If a pin is not in that table, the common pull-enable/pull-select path is used, with `mt8365_set_clr_mode()` available for the MT8365 register-update mode described in the shared devdata. Input-enable and Schmitt requests route through `mtk_pconf_spec_set_ies_smt_range()` and the MT8365 `ies` or `smt` tables.

## Dependencies

This file depends on `pinctrl-mtk-common.h` for the legacy MediaTek pinctrl data structures, macros, and common probe entry point. It depends on `pinctrl-mtk-mt8365.h` for the actual `mtk_pins_mt8365` pin/function table. It also uses generic pinctrl DT bindings for packed `pinmux` values, the platform-driver and regmap APIs, and the shared EINT debounce table named in `mt8365_pinctrl_data`.

## Integration points

Board device trees bind with `"mediatek,mt8365-pinctrl"` and then use the legacy MediaTek pinctrl DT format consumed by `mtk_pctrl_dt_subnode_to_map()`: `pinmux` entries encode pin number and function number, while generic pinconf properties drive pull, input-enable, Schmitt, output level, and drive-strength configuration. GPIO consumers use the GPIO chip registered by the common core. Interrupt consumers use the EINT bridge when the node is an interrupt controller; this file advertises 160 AP EINTs and 160 debounce counters.

## Risks

- The per-pin drive array is dense but hand-authored; wrong offsets or bit positions can alter a neighboring pin's drive strength.
- `mt8365_set_clr_mode()` converts any `regmap_update_bits()` failure to `-EINVAL`, which hides the original regmap error value.
- The special PUPD table and the normal pull-enable/pull-select offsets overlap in behavior. A pin missing from `mt8365_spec_pupd[]` may be programmed with the wrong pull model.
- Input-enable and Schmitt tables group many pins under shared bits, so one pinconf request can intentionally affect a whole electrical group.
- `type1_start` and `type1_end` are both 145, effectively selecting the first regmap for all listed pins; future changes around pin count or dual-regmap behavior need care.

## Test/build signals

Compile-time validation checks the table types, `mtk_pins_mt8365` reference, and common-core callbacks. Probe validation should confirm a `"mediatek,mt8365-pinctrl"` node registers pinctrl, GPIO, and EINT successfully. Functional tests should cover mux selection, GPIO direction and data, drive strengths from all three drive groups, pull-disable/pull-up/pull-down for both normal and `mt8365_spec_pupd[]` pins, input-enable and Schmitt on shared-bit groups, and EINT debounce over the advertised 160 lines.
