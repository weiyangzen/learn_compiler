# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt8183.c

## Purpose

This file defines the MediaTek MT8183 pin controller using the newer `pinctrl-paris` descriptor model. It maps each supported pin-control register type to one or more `mtk_pin_field_calc` ranges, declares the MT8183 register base names, describes EINT hardware, and registers a platform driver whose probe is handled by `mtk_paris_pinctrl_probe`.

## Important APIs/Data Structures

- `PIN_FIELD_BASE()` and `PINS_FIELD_BASE()` wrap `PIN_FIELD_CALC()` with a 32-bit register width and distinguish per-pin fields from shared fields.
- `mt8183_pin_mode_range`, `mt8183_pin_dir_range`, `mt8183_pin_di_range`, and `mt8183_pin_do_range` cover pins 0-192 in regular GPIO/mux register blocks.
- `mt8183_pin_ies_range`, `mt8183_pin_smt_range`, `mt8183_pin_pullen_range`, `mt8183_pin_pullsel_range`, `mt8183_pin_drv_range`, `mt8183_pin_pupd_range`, `mt8183_pin_r0_range`, and `mt8183_pin_r1_range` encode SoC-specific pinconf fields across multiple IO configuration bases.
- `mt8183_pin_e1e0en_range`, `mt8183_pin_e0_range`, and `mt8183_pin_e1_range` support advanced drive controls.
- `mt8183_reg_cals` maps `PINCTRL_PIN_REG_*` enum slots to the range arrays via `MTK_RANGE()`.
- `mt8183_data` is the central `struct mtk_pin_soc` passed through device-tree match data.

## Control Flow

At `arch_initcall`, `mt8183_pinctrl_init()` registers `mt8183_pinctrl_driver`. Device tree compatible `mediatek,mt8183-pinctrl` supplies `mt8183_data` to `mtk_paris_pinctrl_probe`. The Paris core then uses `reg_cal` entries to resolve each pin operation into a base index, register offset, bit position, and field width. Bias, drive, advanced pull, and advanced drive operations dispatch through function pointers in `mt8183_data`.

## Dependencies

This file depends on `pinctrl-mtk-mt8183.h` for `mtk_pins_mt8183` and any related pin metadata, and on `pinctrl-paris.h` for the Paris pinctrl data structures, register enum, probe function, PM ops, and pinconf helpers. It uses shared debounce timings `debounce_time_mt6765`. The source comments identify nine IO configuration bases: `iocfg0` through `iocfg8`, with physical addresses documented in comments and logical names listed in `mt8183_pinctrl_register_base_names`.

## Integration Points

The device tree compatible is `mediatek,mt8183-pinctrl`. Register base names are `iocfg0`, `iocfg1`, `iocfg2`, `iocfg3`, `iocfg4`, `iocfg5`, `iocfg6`, `iocfg7`, and `iocfg8`. EINT integration uses `port_mask = 7`, `ports = 6`, `ap_num = 212`, `db_cnt = 13`, and `debounce_time_mt6765`. Pinconf integration uses `mtk_pinconf_bias_set_combo`, `mtk_pinconf_bias_get_combo`, `mtk_pinconf_drive_set_rev1`, `mtk_pinconf_drive_get_rev1`, `mtk_pinconf_adv_pull_get/set`, and `mtk_pinconf_adv_drive_get/set`.

## Risks

The largest risk is consistency between `mt8183_reg_cals`, `base_names`, and the device tree reg-names order. A wrong `_i_base` value or base-name order sends pinconf writes to the wrong IO block. Shared-field ranges created with `PINS_FIELD_BASE` must be used only where hardware intentionally shares bits across pins. Advanced drive uses separate enable/E0/E1 ranges rather than raw advanced-drive registers, so copying patterns from MT8186 or MT8188 would be unsafe. Because mode/direction/data ranges cover 0-192 while EINT `ap_num` is 212, pin and interrupt numbering must be validated against the header and hardware bindings.

## Test/Build Signals

Build should compile this file with the Paris framework and the MT8183 pin header. Runtime probe should show `mt8183-pinctrl` bound through `mediatek,mt8183-pinctrl` and all nine named IO bases resolved. Functional tests should cover GPIO direction/value, mux mode, regular pull enable/select pins, special PUPD/R0/R1 pins, and advanced drive controls. Suspend/resume should exercise `mtk_paris_pinctrl_pm_ops`.
