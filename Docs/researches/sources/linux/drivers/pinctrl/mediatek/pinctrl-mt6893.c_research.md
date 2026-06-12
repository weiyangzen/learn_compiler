# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt6893.c

## Purpose

This file provides the MediaTek MT6893 pin controller description used by the shared Paris pinctrl driver. It maps 220 pins to GPIO/mux fields and detailed electrical controls, including pull-up/down variants, PUPD/R0/R1, advanced drive, and resistance-select fields across ten register bases.

## Important APIs/Data Structures

- `PIN_FIELD_BASE()` and `PINS_FIELD_BASE()` wrap `PIN_FIELD_CALC()` for 32-bit register fields with a SoC register-bank index.
- Basic GPIO tables `mt6893_pin_mode_range[]`, `mt6893_pin_dir_range[]`, `mt6893_pin_di_range[]`, and `mt6893_pin_do_range[]` cover pins 0-219.
- Electrical tables include `mt6893_pin_smt_range[]`, `mt6893_pin_ies_range[]`, `mt6893_pin_pu_range[]`, `mt6893_pin_pd_range[]`, `mt6893_pin_drv_range[]`, `mt6893_pin_pupd_range[]`, `mt6893_pin_r0_range[]`, `mt6893_pin_r1_range[]`, `mt6893_pin_drv_adv_range[]`, and `mt6893_pin_rsel_range[]`.
- `mt6893_pull_type[]` classifies each pin as `MTK_PULL_PU_PD_TYPE`, `MTK_PULL_PUPD_R1R0_TYPE`, or `MTK_PULL_PU_PD_RSEL_TYPE`.
- `mt6893_pinctrl_register_base_name[]` lists the expected bases: `base`, `rm`, `bm`, `bl`, `br`, `lm`, `lb`, `rt`, `lt`, and `tl`.
- `mt6893_reg_cals[]` binds common register IDs to MT6893 field ranges, including `DRV_ADV` and `RSEL`; `PINCTRL_PIN_REG_SR` is mapped to the direction range.
- `mt6893_eint_hw` sets 7 EINT ports, AP interrupt count 224, 32 debounce counters, and `debounce_time_mt6765`.
- `mt6893_data` selects `mtk_pins_mt6893`, `nfuncs = 8`, combo bias callbacks, revision-1 drive callbacks, and raw advanced-drive callbacks.

## Control Flow

`arch_initcall(mt6893_pinctrl_init)` registers the MT6893 platform driver. The `mediatek,mt6893-pinctrl` OF match attaches `mt6893_data` to the device, and `mtk_paris_pinctrl_probe` performs the shared setup. After probe, pinmux and pinconf operations flow through `mt6893_reg_cals[]`, while bias behavior also consults `mt6893_pull_type[]`.

## Dependencies

The file includes `<linux/module.h>`, `pinctrl-mtk-mt6893.h`, and `pinctrl-paris.h`. It depends on common MediaTek Paris structures, the MT6893 generated/static pin table, common combo bias helpers, revision-1 drive helpers, raw advanced-drive helpers, and Paris sleep PM operations.

## Integration Points

The OF compatible string is `mediatek,mt6893-pinctrl`. Device-tree register resources must match the ten base-name strings and order expected by the range tables. EINT is integrated through the common MediaTek EINT metadata in `mt6893_eint_hw`. Sleep/resume support is connected with `pm_sleep_ptr(&mtk_paris_pinctrl_pm_ops)`.

## Risks

The ten-bank register model creates a high risk of subtle per-bank mapping errors. Pull behavior is split across three pull-type classes, so `mt6893_pull_type[]` must match both hardware capability and the populated PU/PD/PUPD/R0/R1/RSEL ranges. The file mixes revision-1 drive helpers with raw advanced-drive helpers, so drive-strength behavior should be tested separately for standard and advanced drive properties. The `SR` mapping to the direction range is unusual and should be verified before relying on slew-rate behavior.

## Test/Build Signals

Build signals include clean compilation with the MT6893 pin header and shared Paris driver, plus resolution of raw advanced-drive helpers. Runtime signals include successful probe for `mt6893-pinctrl`, mapping of all ten bases, correct mux/direction/value operations across pins 0-219, bias tests for all three pull-type classes, standard and advanced drive tests, RSEL behavior, EINT debounce operation, and suspend/resume smoke testing.
