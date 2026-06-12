# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt8195.c

## Purpose

This file is the MediaTek MT8195 SoC data driver for the common MediaTek Paris pinctrl implementation. It defines the register-field layout for MT8195 pin muxing, GPIO direction/value access, input-enable and Schmitt controls, pull configuration, drive strength, advanced drive, resistor selection, and external interrupt hardware metadata.

The implementation is almost entirely static data. Pins 0 through 144 are covered by the generic mode, direction, input, and output register ranges. Electrical control coverage is SoC-specific and includes both single-pin fields and shared fields that intentionally cover multiple adjacent pins.

## Important APIs and Data Structures

The central object is `mt8195_data`, a `struct mtk_pin_soc` consumed by `mtk_paris_pinctrl_probe`. It connects local register calculation tables, the `mtk_pins_mt8195` pin list, base-name metadata, pull-type metadata, optional RSEL value mappings, EINT hardware data, and shared pinconf callbacks.

Important tables include:

- `mt8195_pin_mode_range`, `mt8195_pin_dir_range`, `mt8195_pin_di_range`, and `mt8195_pin_do_range`: contiguous mappings for pins 0-144.
- `mt8195_pin_ies_range`: 144 input-enable entries.
- `mt8195_pin_smt_range`: 105 Schmitt-trigger entries, including some `PINS_FIELD_BASE` shared fields.
- `mt8195_pin_pu_range` and `mt8195_pin_pd_range`: 96 simple pull-up and pull-down mappings.
- `mt8195_pin_pupd_range`, `mt8195_pin_r0_range`, and `mt8195_pin_r1_range`: 48 mappings for the PUPD/R0/R1 pull model.
- `mt8195_pin_drv_range`: 111 drive-strength entries, with several shared `PINS_FIELD_BASE` fields for grouped pins.
- `mt8195_pin_drv_adv_range` and `mt8195_pin_rsel_range`: 16 sparse mappings for pins with advanced drive or RSEL capability.
- `mt8195_pin_rsel_val_range`: converts RSEL codes for pins 8-17, 29-30, 34-35, and 44-45 into pull-up/pull-down resistance values.
- `mt8195_pull_type`: one pull-type selector per pin, selecting simple PU/PD, PUPD/R0/R1, or PU/PD/RSEL behavior.

The local `PIN_FIELD_BASE` and `PINS_FIELD_BASE` macros are wrappers around `PIN_FIELD_CALC` with 32-bit register width. `PINS_FIELD_BASE` is significant in this file because grouped pins often share a drive or Schmitt register field.

## Control Flow

Initialization happens in `mt8195_pinctrl_init()`, registered with `arch_initcall`. It registers the `mt8195-pinctrl` platform driver. Device-tree matching uses `mediatek,mt8195-pinctrl`, and the match entry provides `&mt8195_data` to the common Paris probe.

At probe time, the common driver consumes the MT8195 descriptor, maps the named register bases, registers pinctrl/GPIO functionality, and uses `mt8195_reg_cals` to resolve pin register operations. Bias requests use the shared combo bias callbacks and the local pull-type/RSEL tables. Drive requests use the rev1 drive callbacks and raw advanced-drive callbacks.

## Dependencies

The file includes `pinctrl-mtk-mt8195.h` and `pinctrl-paris.h`. The MT8195 header supplies the pin descriptors and SoC-specific constants referenced here. The Paris header supplies shared pinctrl data structures, macros, PM hooks, and the common probe and pinconf callback APIs.

The file depends on shared MediaTek functions and data: `mtk_paris_pinctrl_probe`, `mtk_paris_pinctrl_pm_ops`, `mtk_pinconf_bias_set_combo`, `mtk_pinconf_bias_get_combo`, `mtk_pinconf_drive_set_rev1`, `mtk_pinconf_drive_get_rev1`, `mtk_pinconf_adv_drive_get_raw`, `mtk_pinconf_adv_drive_set_raw`, and `debounce_time_mt6765`.

## Integration Points

The primary platform integration point is the device-tree compatible string `mediatek,mt8195-pinctrl`. Register resources are identified by seven base names: `iocfg0`, `iocfg_bm`, `iocfg_bl`, `iocfg_br`, `iocfg_lm`, `iocfg_rb`, and `iocfg_tl`. Numeric base indexes embedded in the register field tables must match this ordering.

External interrupt integration is defined by `mt8195_eint_hw`: port mask `0xf`, 7 ports, 225 AP interrupt lines, 32 debounce counters, and MT6765 debounce timing. Power management is integrated through `pm_sleep_ptr(&mtk_paris_pinctrl_pm_ops)` in the platform driver.

## Risks

Sparse and grouped table coverage is the main risk. The basic GPIO ranges cover pins 0-144, while IES, SMT, PU/PD, drive, and RSEL tables have narrower or grouped coverage. This is likely intentional hardware modeling, but it makes table/header drift easy to miss during review.

The shared `PINS_FIELD_BASE` entries are especially sensitive because one register field affects multiple pins. Incorrectly changing a grouped entry into single-pin entries, or changing its pin span, can alter behavior for several pins at once.

Pull configuration relies on exact alignment among `mt8195_pull_type`, PU/PD ranges, PUPD/R0/R1 ranges, and RSEL ranges. RSEL support is limited to pins 8-17, 29-30, 34-35, and 44-45; those pins also require correct `PIN_RSEL` value tables.

The driver also omits a per-SoC `.eint_pin` assignment, so EINT behavior depends on the common pin list and EINT hardware metadata being sufficient for MT8195.

## Test and Build Signals

The basic build signal is successful compilation with the MT8195 header and the Paris pinctrl core. There are no local unit tests. Runtime validation requires a device tree that exposes `mediatek,mt8195-pinctrl` with all seven register bases in the expected order.

Useful runtime signals include successful probe, correct mux selection for functions 0-7, GPIO direction/value behavior, working bias settings across PU/PD, PUPD/R0/R1, and RSEL pins, valid drive and advanced-drive changes on covered pins, suspend/resume through the Paris PM hooks, and EINT operation across the configured 225 AP interrupt lines.
