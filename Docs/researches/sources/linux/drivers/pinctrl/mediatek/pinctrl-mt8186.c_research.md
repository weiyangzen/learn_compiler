# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt8186.c

## Purpose

This file defines the MediaTek MT8186 pin controller using the `pinctrl-paris` framework. It supplies field-calculation tables for GPIO, mux, input-enable, Schmitt-trigger, pull-up, pull-down, special PUPD/R0/R1, drive strength, advanced drive, and resistor-selection controls, then registers a platform driver that delegates probe and runtime behavior to the Paris common code.

## Important APIs/Data Structures

- `PIN_FIELD_BASE()` and `PINS_FIELD_BASE()` wrap `PIN_FIELD_CALC()` for MT8186's multi-base IO configuration layout.
- `mt8186_pin_mode_range`, `mt8186_pin_dir_range`, `mt8186_pin_di_range`, and `mt8186_pin_do_range` cover pins 0-184 in regular mux/GPIO blocks.
- `mt8186_pin_ies_range` and `mt8186_pin_smt_range` map input-enable and Schmitt-trigger fields across seven IO bases.
- `mt8186_pin_pu_range`, `mt8186_pin_pd_range`, `mt8186_pin_pupd_range`, `mt8186_pin_r0_range`, and `mt8186_pin_r1_range` describe the combo bias and advanced pull register model.
- `mt8186_pin_drv_range` and `mt8186_pin_drv_adv_range` describe normal and raw advanced drive fields.
- `mt8186_pin_rsel_range` plus `mt8186_pin_rsel_val_range` provide resistor-selection support.
- `mt8186_reg_cals` maps Paris `PINCTRL_PIN_REG_*` slots to those arrays.
- `mt8186_data` is the `struct mtk_pin_soc` used as match data.

## Control Flow

`mt8186_pinctrl_init()` registers the platform driver during `arch_initcall`. Matching compatible `mediatek,mt8186-pinctrl` passes `mt8186_data` to `mtk_paris_pinctrl_probe`. The Paris core uses the `reg_cal` table to translate pinctrl and pinconf requests into base-indexed register operations. Bias operations use combo helpers and the SoC's `pull_type`; drive operations use rev1 drive helpers; advanced drive uses raw advanced-drive helpers; resistor selection uses the `pin_rsel` value table.

## Dependencies

The file depends on `pinctrl-mtk-mt8186.h` for `mtk_pins_mt8186`, `mt8186_pull_type`, and pin metadata, and on `pinctrl-paris.h` for register calculation structures, probe/PM hooks, and pinconf helper functions. It uses `debounce_time_mt6765` for EINT debounce. The comment documents seven hardware bases, and `mt8186_pinctrl_register_base_names` names them as `iocfg0`, `iocfg_lt`, `iocfg_lm`, `iocfg_lb`, `iocfg_bl`, `iocfg_rb`, and `iocfg_rt`.

## Integration Points

The device tree compatible is `mediatek,mt8186-pinctrl`. The driver expects seven named IO configuration regmaps in the same order as `base_names`. EINT metadata declares `port_mask = 0xf`, `ports = 7`, `ap_num = 217`, `db_cnt = 32`, and `debounce_time_mt6765`. Pinmux supports `nfuncs = 8` and GPIO mode `gpio_m = 0`. Power management is integrated through `mtk_paris_pinctrl_pm_ops`.

## Risks

Table volume is the primary risk: many single-pin field entries make off-by-one pin ranges, base-index mistakes, and bit-position transpositions easy. MT8186 uses separate `PU` and `PD` fields as well as special `PUPD/R0/R1`; the bias helper depends on `mt8186_pull_type` choosing the correct model per pin. `RSEL` support requires the field table and value table to stay synchronized. `mt8186_reg_cals` has no TDSEL/RDSEL entries, unlike MT8188, so enabling such configs would require deliberate table additions rather than generic code assumptions.

## Test/Build Signals

Build validation should confirm `mt8186_pull_type`, `mt8186_pin_rsel_val_range`, and `mtk_pins_mt8186` are available from the MT8186 header. Runtime validation should confirm successful probe with all seven reg-name bases, mux selection across eight functions, EINT registration for the declared AP count, and bias operations for pins using PU/PD versus PUPD/R0/R1. Drive tests should cover both normal drive strength and raw advanced-drive fields, plus resistor-selection get/set paths.
