# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt8188.c

## Purpose

This file defines the MediaTek MT8188 pin controller with the `pinctrl-paris` framework. It describes a five-base IO configuration layout and supplies field tables for mux/GPIO, Schmitt trigger, input enable, transmit/receive selection, combo pull controls, special PUPD/R0/R1 controls, pull-up/pull-down controls, drive strength, advanced drive strength, and resistor selection.

## Important APIs/Data Structures

- `PIN_FIELD_BASE()` and `PINS_FIELD_BASE()` wrap `PIN_FIELD_CALC()` for base-indexed MT8188 register fields.
- `mt8188_pin_mode_range`, `mt8188_pin_dir_range`, `mt8188_pin_di_range`, and `mt8188_pin_do_range` cover pins 0-177 in regular GPIO/mux blocks.
- `mt8188_pin_smt_range` and `mt8188_pin_ies_range` map Schmitt-trigger and input-enable controls.
- `mt8188_pin_tdsel_range` and `mt8188_pin_rdsel_range` add transmit/receive selection support not present in every MT818x file.
- `mt8188_pin_pupd_range`, `mt8188_pin_r0_range`, `mt8188_pin_r1_range`, `mt8188_pin_pu_range`, and `mt8188_pin_pd_range` describe bias and special pull controls.
- `mt8188_pin_drv_range`, `mt8188_pin_drv_adv_range`, and `mt8188_pin_rsel_range` describe drive strength, raw advanced drive, and resistor-selection fields.
- `mt8188_pin_rsel_val_range` maps pins to supported resistor-selection values.
- `mt8188_reg_cals` and `mt8188_data` connect the tables to the Paris core.

## Control Flow

`mt8188_pinctrl_init()` registers the platform driver at `arch_initcall`. Device tree compatible `mediatek,mt8188-pinctrl` passes `mt8188_data` to `mtk_paris_pinctrl_probe`. The Paris core resolves each pinctrl request by looking up the relevant `PINCTRL_PIN_REG_*` entry in `mt8188_reg_cals`, selecting the corresponding base regmap from `base_names`, and applying the calculated offset/bit/width. Bias, drive, and advanced drive requests dispatch through the helper callbacks stored in `mt8188_data`.

## Dependencies

The file includes `linux/module.h`, `pinctrl-mtk-mt8188.h`, and `pinctrl-paris.h`. The MT8188 header supplies `mtk_pins_mt8188`, `mt8188_pull_type`, and related pin metadata. The Paris header supplies `struct mtk_pin_soc`, field calculation helpers, register enums, probe, PM ops, and pinconf callbacks. EINT debounce uses `debounce_time_mt6765`. The source comment documents five hardware bases, and `mt8188_pinctrl_register_base_name` names them `iocfg0`, `iocfg_rm`, `iocfg_lt`, `iocfg_lm`, and `iocfg_rt`.

## Integration Points

The device tree compatible is `mediatek,mt8188-pinctrl`. The driver expects five named IO configuration regmaps in base-name order. EINT metadata declares `port_mask = 0xf`, `ports = 7`, `ap_num = 225`, `db_cnt = 32`, and `debounce_time_mt6765`. Pinmux supports `nfuncs = 8` and GPIO mode `gpio_m = 0`. Power management uses `mtk_paris_pinctrl_pm_ops`, and the file exports `MODULE_DESCRIPTION("MediaTek MT8188 Pinctrl Driver")`.

## Risks

MT8188 has the broadest register-calculation surface in this group. Base-index mistakes are especially risky because only five named bases cover many distinct field groups. TDSEL/RDSEL tables are additional integration points that must not be omitted from board-level pin configuration tests. Bias behavior depends on `mt8188_pull_type`, `PU/PD` tables, and special `PUPD/R0/R1` tables agreeing per pin. RSEL support requires both field and value tables to remain consistent. The `.driver.pm` initializer lacks a trailing comma after `pm_sleep_ptr(...)`, which is syntactically valid but easy to disturb during edits.

## Test/Build Signals

Build should verify that MT8188 header data, Paris helper APIs, and module metadata compile together. Runtime probe should confirm all five reg-name bases resolve and that `mt8188-pinctrl` binds through `mediatek,mt8188-pinctrl`. Functional tests should cover GPIO direction/value, mux across eight functions, IES/SMT, TDSEL/RDSEL, combo bias across pull models, raw advanced drive, RSEL get/set, EINT debounce, and suspend/resume through Paris PM ops.
