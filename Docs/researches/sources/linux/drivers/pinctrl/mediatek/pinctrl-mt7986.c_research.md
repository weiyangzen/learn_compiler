# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt7986.c

## Purpose

This file provides MT7986 pinctrl data for two package variants, MT7986A and MT7986B. It shares register calculators, group definitions, functions, and pinconf behavior while using separate pin descriptor arrays, EINT metadata, OF matches, probes, and platform drivers for the two compatibles.

## Important APIs/Data Structures

- `MT7986_PIN()` wraps `MTK_PIN()` with GPIO mode `0`, EINT number equal to the pin number, and drive group `DRV_GRP4`.
- `MT7986_NOT_BALLOUT_PIN()` represents package positions that are not bonded out by creating descriptors with a number and `NULL` name.
- `PIN_FIELD_BASE()` describes register fields with an explicit register-base index. `mt7986_pinctrl_register_base_names[]` names the bases as `gpio`, `iocfg_rt`, `iocfg_rb`, `iocfg_lt`, `iocfg_lb`, `iocfg_tr`, and `iocfg_tl`.
- `mt7986_pin_*_range[]` arrays cover mode, direction, input, output, IES, SMT, PU, PD, drive, PUPD, R0, and R1.
- `mt7986_reg_cals[]` shares those calculators across both variants.
- `mt7986a_pins[]` and `mt7986b_pins[]` model package-specific pin availability. `mt7986_groups[]` contains 39 mux groups, and `mt7986_functions[]` exposes 12 functions: audio, emmc, eth, i2c, led, flash, pcie, pwm, spi, uart, watchdog, and wireless front-end.
- `mt7986a_data` and `mt7986b_data` select their own pins and EINT hardware but share groups, functions, register calculators, base names, pull types, combo bias callbacks, advanced pulls, and rev1 drive callbacks.

## Control Flow

Two platform drivers are registered by `arch_initcall`: `mt7986a_pinctrl_init()` and `mt7986b_pinctrl_init()`. The `mediatek,mt7986a-pinctrl` compatible probes through `mt7986a_pinctrl_probe()` with `mt7986a_data`; `mediatek,mt7986b-pinctrl` probes through `mt7986b_pinctrl_probe()` with `mt7986b_data`. Both delegate to `mtk_moore_pinctrl_probe()`.

## Dependencies

The direct dependency is `pinctrl-moore.h`. Correct operation depends on the common Moore framework, the named IO configuration resources, and helper callbacks for bias, combo bias, advanced pull, and rev1 drive configuration.

## Integration Points

Board device trees choose the A or B compatible according to package variant, then select shared function/group names. The shared group table means groups must be valid against both descriptor sets or protected by not-bonded descriptors where needed. EINT consumers use variant-specific `mt7986a_eint_hw` or `mt7986b_eint_hw`, both with seven ports and debounce count 16.

## Risks

Variant handling is the central risk. A group that references a pin not bonded on one package can produce unusable board states unless the variant descriptor intentionally models that absence. Since both variants share register calculators, any field-table change affects both. Pull handling combines several mechanisms and depends on `mt7986_pull_type`; mismatches could make pull-up/down requests program the wrong registers. Register-base index mistakes are also high impact because fields are distributed across seven IO configuration regions.

## Test/Build Signals

There are no in-file tests. Build coverage should verify both platform drivers compile and both `mt7986a_data` and `mt7986b_data` reference valid shared symbols. Runtime validation should bind both compatibles on appropriate hardware or emulated platform data, apply representative pinmux states for Ethernet, flash, PCIe, UART, SPI, I2C, PWM, audio, and wireless groups, and exercise GPIO, EINT, drive-strength, and advanced pull configuration.
