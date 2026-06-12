# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt6878.c

## Purpose

This file describes the MediaTek MT6878 pin controller for the common Paris pinctrl framework. It maps MT6878 pins to GPIO, mux, electrical, pull, drive, advanced drive, resistance-select, and EINT register fields spread across ten GPIO/IOCFG register bases.

## Important APIs/Data Structures

- `PIN_FIELD_BASE()` and `PINS_FIELD_BASE()` wrap `PIN_FIELD_CALC()` with 32-bit register fields and a bank index for MT6878's multiple IOCFG regions.
- Basic GPIO tables `mt6878_pin_mode_range[]`, `mt6878_pin_dir_range[]`, `mt6878_pin_di_range[]`, and `mt6878_pin_do_range[]` cover pins 0-195.
- Electrical and bias tables include `mt6878_pin_ies_range[]`, `mt6878_pin_smt_range[]`, `mt6878_pin_pu_range[]`, `mt6878_pin_pd_range[]`, `mt6878_pin_pupd_range[]`, `mt6878_pin_r0_range[]`, `mt6878_pin_r1_range[]`, `mt6878_pin_drv_range[]`, `mt6878_pin_drv_adv_range[]`, and `mt6878_pin_rsel_range[]`.
- `mt6878_pull_type[]` classifies each pin's pull implementation, including PUPD/R1/R0-style entries.
- `mt6878_pinctrl_register_base_names[]` names `gpio`, `iocfg_bl`, `iocfg_bm`, `iocfg_br`, `iocfg_bl1`, `iocfg_br1`, `iocfg_lm`, `iocfg_lt`, `iocfg_rm`, and `iocfg_rt`.
- `mt6878_eint_hw` configures EINT metadata with port mask 31, one port, AP interrupt count 216, 36 debounce counters, and `debounce_time_mt6878`.
- `mt6878_reg_cals[]` maps common pinctrl register IDs to the MT6878 tables, including `DRV_ADV` and `RSEL`. `PINCTRL_PIN_REG_SR` intentionally points at the direction range in this file.
- `mt6878_data` references `mtk_pins_mt6878`, `eint_pins_mt6878`, EINT hardware, pull type data, combo bias helpers, and advanced-drive helpers.

## Control Flow

`arch_initcall(mt6878_pinctrl_init)` registers the MT6878 platform driver. A device-tree node matching `mediatek,mt6878-pinctrl` provides `mt6878_data` to `mtk_paris_pinctrl_probe`. The common driver maps the ten register bases, registers pins and EINT-capable pins, installs sleep PM operations, and uses `mt6878_reg_cals[]` to serve mux, GPIO, pinconf, drive, advanced-drive, pull, and EINT operations.

## Dependencies

The file depends on `<linux/module.h>`, `pinctrl-mtk-mt6878.h`, and `pinctrl-paris.h`. It uses shared MediaTek structures and helpers such as `struct mtk_pin_soc`, `struct mtk_eint_hw`, `MTK_RANGE`, `mtk_pinconf_bias_set_combo`, `mtk_pinconf_adv_drive_set`, and `mtk_paris_pinctrl_pm_ops`.

## Integration Points

The OF compatible string is `mediatek,mt6878-pinctrl`. Board device trees must expose ten register resources with names matching `mt6878_pinctrl_register_base_names[]`. The SoC descriptor integrates both the full pin table (`mtk_pins_mt6878`) and the EINT pin table (`eint_pins_mt6878`). Power-management integration is enabled through `pm_sleep_ptr(&mtk_paris_pinctrl_pm_ops)`.

## Risks

The table volume and ten-bank addressing make MT6878 especially sensitive to base-index mistakes. Pull behavior depends on both register calculator coverage and `mt6878_pull_type[]`, so the two must stay synchronized with the pin count. Advanced drive and resistance-select controls add more per-pin capability variation; consumers may observe partial support if a pin lacks the expected table entry. The `PINCTRL_PIN_REG_SR` mapping to `mt6878_pin_dir_range` is unusual and should be treated as intentional only if confirmed against the shared driver expectations and hardware documentation.

## Test/Build Signals

Build signals include clean compilation with MT6878 pin/eint headers and no unresolved advanced-drive symbols. Runtime signals include successful probe, mapping of all ten register bases, registration of EINT pins, successful suspend/resume callback wiring, and pinconf tests for bias, Schmitt, IES, standard drive, advanced drive, RSEL, and EINT debounce across representative pin banks.
