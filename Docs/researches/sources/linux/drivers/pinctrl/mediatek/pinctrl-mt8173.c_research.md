# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt8173.c

## Purpose

This file defines the MediaTek MT8173 pin controller data and platform driver. It uses `pinctrl-mtk-common` and supplies MT8173-specific special pull definitions, Schmitt-trigger and input-enable ranges, drive-strength tables, register offsets, and EINT metadata. Compared with the simplest common drivers, it has a small local probe wrapper that passes static devdata directly to `mtk_pctrl_init()`.

## Important APIs/Data Structures

- `DRV_BASE` is the base offset used by much of the drive-strength table.
- `mt8173_spec_pupd` maps keypad and MSDC-related pins to same-register PUPD/R0/R1 fields through `MTK_PIN_PUPD_SPEC_SR`.
- `mt8173_smt_set` maps Schmitt-trigger controls over general pins and specialized MSDC register blocks.
- `mt8173_ies_set` maps input-enable controls over corresponding ranges, often using nearby but distinct register offsets from SMT.
- `mt8173_drv_grp` defines the three drive group classes.
- `mt8173_pin_drv` maps individual pins to drive register offsets and classes.
- `mt8173_pinctrl_data` is the `struct mtk_pinctrl_devdata` used by the common core.
- `mt8173_pinctrl_probe()` calls `mtk_pctrl_init(pdev, &mt8173_pinctrl_data, NULL)`.

## Control Flow

`mtk_pinctrl_init()` registers the platform driver at `arch_initcall`. Matching uses compatible `mediatek,mt8173-pinctrl`, then `mt8173_pinctrl_probe()` initializes the common MediaTek pinctrl device with MT8173 data. After probe, pinmux, GPIO, drive, pull, IES, SMT, and EINT operations are handled by common code using this file's tables. Special pulls use `mtk_pctrl_spec_pull_set_samereg`; IES and SMT changes use `mtk_pconf_spec_set_ies_smt_range`.

## Dependencies

The file includes Linux init, platform-device, OF, pinctrl, regmap, and generic pinconf headers, plus `dt-bindings/pinctrl/mt65xx.h`. Local dependencies are `pinctrl-mtk-common.h` and `pinctrl-mtk-mt8173.h`. It uses common power-management hooks through `mtk_eint_pm_ops`, debounce timings from `debounce_time_mt2701`, and the common initialization function `mtk_pctrl_init`.

## Integration Points

The device tree compatible is `mediatek,mt8173-pinctrl`. The driver integrates with EINT using `port_mask = 7`, `ports = 6`, `ap_num = 224`, `db_cnt = 16`, and `debounce_time_mt2701`. GPIO and mux register offsets are supplied as direction `0x0000`, pull enable `0x0100`, pull select `0x0200`, output `0x0400`, input `0x0500`, and pinmux `0x0600`. Suspend/resume integration is through `.pm = pm_sleep_ptr(&mtk_eint_pm_ops)`.

## Risks

The drive table contains duplicate entries for pin 85 with different offsets, which may reflect multiple electrical controls or may be a table hazard; changes around that pin need care. Many MSDC pins use specialized register blocks outside `DRV_BASE`, so applying generic offset assumptions would break storage pin configuration. `type1_start` and `type1_end` are both 135, making final-pin address classification sensitive. The match table does not attach `.data`; this is intentional because the local probe passes `mt8173_pinctrl_data`, but converting to `mtk_pctrl_common_probe` would require updating the match data.

## Test/Build Signals

Build should confirm `mtk_pctrl_init`, `mtk_eint_pm_ops`, and `mtk_pins_mt8173` are available. Runtime validation should check probe for `mediatek,mt8173-pinctrl`, EINT registration up to the declared AP count, and pinconf behavior on keypad pins 119-124 plus all MSDC groups. Regression tests should include drive-strength reads/writes around duplicate pin 85 and specialized MSDC offsets.
