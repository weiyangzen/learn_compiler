# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt6779.c

## Purpose

This file describes the MediaTek MT6779 pin controller for the shared MediaTek Paris pinctrl driver. It supplies the SoC-specific register field calculators for GPIO mode, GPIO data, electrical pin configuration, pull controls, drive strength, and external interrupt support.

## Important APIs/Data Structures

- `PIN_FIELD_BASE()` and `PINS_FIELD_BASE()` encode 32-bit register field calculations with an explicit register-bank index.
- `mt6779_pin_mode_range[]`, `mt6779_pin_dir_range[]`, `mt6779_pin_di_range[]`, and `mt6779_pin_do_range[]` cover GPIO mode and value operations for pins 0-202 through the GPIO base.
- `mt6779_pin_ies_range[]`, `mt6779_pin_smt_range[]`, `mt6779_pin_pu_range[]`, `mt6779_pin_pd_range[]`, `mt6779_pin_drv_range[]`, `mt6779_pin_pupd_range[]`, `mt6779_pin_r0_range[]`, and `mt6779_pin_r1_range[]` provide the per-pin electrical control map across multiple IOCFG banks.
- `mt6779_reg_cals[]` exposes those tables to the common pinctrl code via `PINCTRL_PIN_REG_*` indices.
- `mt6779_pinctrl_register_base_names[]` defines the expected register-resource names: `gpio`, `iocfg_rm`, `iocfg_br`, `iocfg_lm`, `iocfg_lb`, `iocfg_rt`, `iocfg_lt`, and `iocfg_tl`.
- `mt6779_eint_hw` configures external interrupt handling with 6 ports, AP interrupt count 195, 13 debounce counters, and `debounce_time_mt2701`.
- `mt6779_data` is the SoC descriptor, referencing `mtk_pins_mt6779`, enabling `.ies_present`, and selecting combo bias, raw drive, and advanced-pull callbacks.

## Control Flow

`arch_initcall(mt6779_pinctrl_init)` registers the platform driver early. When a device-tree node matches `mediatek,mt6779-pinctrl`, the platform core invokes `mtk_paris_pinctrl_probe` with `mt6779_data`. The common driver uses the base-name array to map register windows, registers every pin as a group, and consults `mt6779_reg_cals[]` whenever pinmux, GPIO, pinconf, or EINT logic needs a register location.

## Dependencies

The file includes `<linux/module.h>`, `pinctrl-mtk-mt6779.h`, and `pinctrl-paris.h`. It depends on the shared MediaTek pinctrl data model (`struct mtk_pin_field_calc`, `struct mtk_pin_reg_calc`, `struct mtk_pin_soc`, `struct mtk_eint_hw`) and common helper functions for bias, drive, advanced pull, and Paris probing.

## Integration Points

The public OF match is `mediatek,mt6779-pinctrl`, exported through `MODULE_DEVICE_TABLE`. The register names in device tree must match the eight-name list and preserve the table order. `mtk_pins_mt6779` supplies the pin descriptors, while this file supplies the hardware register backing for those descriptors. EINT integration uses the common MediaTek interrupt debounce table selected in `mt6779_eint_hw`.

## Risks

The dense range tables are the fragile part of the file. MT6779 routes different pin classes into different IOCFG regions, so a single bad base index or bit offset can break pulls, Schmitt trigger, drive strength, or input-enable for only a subset of pins. The `.ies_present = true` flag makes IES support part of the advertised SoC behavior; incomplete or incorrect IES ranges can therefore surface as runtime pinconf failures. The AP EINT count of 195 is lower than the 0-202 GPIO pin coverage, so EINT-capable pin assumptions must be checked against the pin data.

## Test/Build Signals

Build signals include clean compilation with `pinctrl-paris` and the MT6779 pin header, plus successful OF modalias generation from `MODULE_DEVICE_TABLE`. Runtime signals include successful probe, successful mapping of all eight register banks, correct GPIO direction/value behavior, working pinmux mode changes across pins 0-202, and pinconf validation for pull, drive, Schmitt, IES, PUPD/R0/R1, and EINT debounce.
