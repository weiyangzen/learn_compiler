# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt6795.c

## Purpose

This file integrates the MediaTek MT6795 pin controller with the shared Paris pinctrl framework. It describes register layouts for legacy-style pull controls, PUPD/R0/R1 controls, drive strength, slew rate, Schmitt/input-enable, GPIO data, and mux mode handling for the MT6795 pin set.

## Important APIs/Data Structures

- `PIN_FIELD15()`, `PIN_FIELD16()`, and `PINS_FIELD16()` wrap `PIN_FIELD_CALC()` for MT6795 register layouts that use 15-pin mode packing and 16-pin packing for most one-bit fields.
- Basic GPIO tables include `mt6795_pin_dir_range[]`, `mt6795_pin_pullen_range[]`, `mt6795_pin_pullsel_range[]`, `mt6795_pin_do_range[]`, `mt6795_pin_di_range[]`, and `mt6795_pin_mode_range[]`, covering pins 0-196.
- Electrical tables include `mt6795_pin_ies_range[]`, `mt6795_pin_smt_range[]`, `mt6795_pin_pupd_range[]`, `mt6795_pin_r0_range[]`, `mt6795_pin_r1_range[]`, `mt6795_pin_drv_range[]`, and `mt6795_pin_sr_range[]`.
- `mt6795_reg_cals[]` maps common pinctrl register operations to the SoC-specific range arrays, including `PULLEN`, `PULLSEL`, `PUPD`, `R0`, `R1`, `SR`, and `DRV`.
- `mt6795_eint_hw` configures 7 EINT ports, AP interrupt count 224, 32 debounce counters, and `debounce_time_mt6795`.
- `mt6795_pull_type[]` classifies each pin as either `MTK_PULL_PULLSEL_TYPE` or `MTK_PULL_PUPD_R1R0_TYPE`.
- `mt6795_data` selects `mtk_default_register_base_names`, `nfuncs = 8`, revision-1 bias/drive callbacks, combo bias callbacks, and advanced pull callbacks.

## Control Flow

`arch_initcall(mtk_pinctrl_init)` registers `mt6795_pinctrl_driver`. A `mediatek,mt6795-pinctrl` device-tree match supplies `mt6795_data` to `mtk_paris_pinctrl_probe`. The common probe maps the default register bases, registers the pins from `mtk_pins_mt6795`, installs suspend/resume support through `mtk_paris_pinctrl_pm_ops`, and later uses `mt6795_reg_cals[]` plus `mt6795_pull_type[]` to translate pinconf requests into register updates.

## Dependencies

The file includes `pinctrl-mtk-mt6795.h` for pin descriptors and `pinctrl-paris.h` for the shared driver contract. It depends on common MediaTek pinconf helpers including revision-1 bias and drive accessors, combo bias accessors, advanced pull accessors, `pm_sleep_ptr`, and the default register base-name list.

## Integration Points

The OF compatible is `mediatek,mt6795-pinctrl`. The pin header must provide `mtk_pins_mt6795` with a pin count consistent with the 0-196 range tables and `mt6795_pull_type[]`. Runtime power-management integration is present through `.pm = pm_sleep_ptr(&mtk_paris_pinctrl_pm_ops)`. EINT support is exposed through the common MediaTek interrupt path using `mt6795_eint_hw`.

## Risks

MT6795 mixes older pull-enable/pull-select controls with PUPD/R0/R1 controls, so the per-pin `mt6795_pull_type[]` table is as important as the register ranges. A mismatch between pull type and available register fields can make bias configuration fail or program the wrong electrical behavior. The mode table uses 15-pin packing while other basic GPIO fields use 16-pin packing, making off-by-one errors likely if the macros are changed. Many specialized ranges target peripheral groups such as keypad, DPI, and MSDC pins, so regressions may be peripheral-specific rather than global.

## Test/Build Signals

Build coverage should confirm the MT6795 object compiles with the Paris pinctrl core and resolves revision-1 pinconf helpers. Runtime signals include successful probe and PM callback registration, working GPIO mode/direction/value paths, correct bias behavior for both pull-select and PUPD/R0/R1 pins, drive/slew-rate configuration, and EINT debounce behavior across the configured 7-port interrupt model.
