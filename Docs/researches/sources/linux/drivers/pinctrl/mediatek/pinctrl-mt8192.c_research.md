# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt8192.c

## Purpose

This file supplies the MediaTek MT8192-specific data for the shared MediaTek Paris pinctrl driver. It describes how MT8192 pins map to mode, GPIO, input-enable, Schmitt trigger, pull, resistor, drive-strength, advanced-drive, and external interrupt registers, then registers a platform driver that hands those tables to the common probe path.

The file is table-oriented. Pins 0 through 228 are covered by the contiguous mode, direction, input, and output register ranges. Electrical controls cover the implemented pin set through large SoC-specific `mtk_pin_field_calc` arrays, with sparse tables for PUPD/R0/R1 and RSEL-capable pins.

## Important APIs and Data Structures

The key descriptor is `mt8192_data`, a `struct mtk_pin_soc`. It provides the Paris core with `mt8192_reg_cals`, `mtk_pins_mt8192`, the number of pins/groups, ten register-base names, pull-type metadata, EINT hardware information, GPIO mode number, and shared bias/drive callbacks.

Important tables include:

- `mt8192_pin_mode_range`, `mt8192_pin_dir_range`, `mt8192_pin_di_range`, and `mt8192_pin_do_range`: single contiguous mappings for pins 0-228.
- `mt8192_pin_smt_range` and `mt8192_pin_ies_range`: 220-entry mappings for Schmitt trigger and input-enable controls.
- `mt8192_pin_pu_range` and `mt8192_pin_pd_range`: 186-entry simple pull-up and pull-down mappings.
- `mt8192_pin_drv_range`: 220-entry standard drive-strength mapping.
- `mt8192_pin_pupd_range`, `mt8192_pin_r0_range`, and `mt8192_pin_r1_range`: 34-entry mappings for pins that use PUPD plus R0/R1 resistor controls.
- `mt8192_pin_drv_adv_range`: 22 advanced-drive entries, including two 5-bit fields for pins 89 and 90 and 3-bit fields for the remaining covered pins.
- `mt8192_pin_rsel_range`: 20 resistor-select entries for pins that support RSEL-style pull resistance selection.
- `mt8192_pull_type`: one pull-type selector per pin, split across simple PU/PD, PUPD/R0/R1, and PU/PD/RSEL models.

The local `PIN_FIELD_BASE` and `PINS_FIELD_BASE` macros adapt `PIN_FIELD_CALC` for 32-bit registers and allow entries to select one of the MT8192 register bases by numeric index.

## Control Flow

The platform driver is registered from `mt8192_pinctrl_init()` through `arch_initcall`. Device-tree matching uses `mediatek,mt8192-pinctrl`, whose match data points to `mt8192_data`. The driver probe is the shared `mtk_paris_pinctrl_probe`.

After a matching platform device is created, the common probe reads the SoC descriptor, maps the register bases named by `mt8192_pinctrl_register_base_names`, registers the pinctrl/GPIO functionality, and uses `mt8192_reg_cals` to translate abstract pinconf requests into concrete base/offset/bit/width operations. Bias and drive operations flow through shared callback functions selected in `mt8192_data`.

## Dependencies

The file includes `<linux/module.h>`, `pinctrl-mtk-mt8192.h`, and `pinctrl-paris.h`. The MT8192 header provides pin descriptors such as `mtk_pins_mt8192` and base-name expectations. The Paris header supplies common data structures, macros, probe code, suspend/resume hooks, and callback declarations.

Runtime behavior depends on shared MediaTek pinconf helpers: `mtk_pinconf_bias_set_combo`, `mtk_pinconf_bias_get_combo`, `mtk_pinconf_drive_set_rev1`, `mtk_pinconf_drive_get_rev1`, `mtk_pinconf_adv_drive_get_raw`, and `mtk_pinconf_adv_drive_set_raw`. External interrupt debounce timing uses `debounce_time_mt6765`.

## Integration Points

The device-tree compatible string is `mediatek,mt8192-pinctrl`. The ten base names are `iocfg0`, `iocfg_rm`, `iocfg_bm`, `iocfg_bl`, `iocfg_br`, `iocfg_lm`, `iocfg_lb`, `iocfg_rt`, `iocfg_lt`, and `iocfg_tl`. Every `i_base` field in the pin calculation tables indexes this array, so the base-name order and the register resources must remain synchronized.

External interrupt integration is described by `mt8192_eint_hw`: port mask 7, 7 ports, 224 AP interrupt numbers, 32 debounce counters, and MT6765 debounce timing. Unlike MT8189 in this subset, this file does not attach a separate `.eint_pin` table in `mt8192_data`; it relies on the common descriptor data supplied through the SoC pin list and EINT hardware metadata.

## Risks

The biggest risk is incorrect register metadata. The source is dense with base indexes, offsets, and bit positions; a single wrong entry can affect one pin or a pin group while still compiling cleanly.

Pin-count alignment also needs care. The simple mode/direction/data ranges cover pins 0-228, while many electrical tables contain 220 entries rather than 229. This may be intentional based on package or valid-pin coverage, but changes to the pin list or header must be checked against these table limits.

Pull behavior is split among 166 simple PU/PD pins, 34 PUPD/R0/R1 pins, and 20 PU/PD/RSEL pins. The `mt8192_pull_type` table must align with the sparse range tables, especially around pins 10-15, 45-56, 118-125, 139-142, 152-155, 160-161, 183-194, and 200-205.

Advanced drive handling is sparse and mixed-width. Pins 89 and 90 use 5-bit advanced-drive fields, while later entries use 3-bit fields, so consumers must rely on the table width instead of assuming a uniform encoding.

## Test and Build Signals

The primary build signal is successful compilation with the MT8192 pinctrl header and Paris core. There are no local tests in this file. Runtime validation requires an MT8192 device tree with `mediatek,mt8192-pinctrl`, all ten register bases available, and successful probe by `mtk_paris_pinctrl_probe`.

Useful system-level signals are correct GPIO direction/value behavior, successful pin mux selection for functions 0-7, working bias changes for all three pull models, sane drive-strength and advanced-drive behavior on covered pins, suspend/resume through `mtk_paris_pinctrl_pm_ops`, and EINT operation across the configured 224 AP interrupt lines.
