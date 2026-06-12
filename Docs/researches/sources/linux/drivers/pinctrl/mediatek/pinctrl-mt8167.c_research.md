# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt8167.c

## Purpose

This file provides the MediaTek MT8167 pin controller data and platform-driver registration. It is a table-driven `pinctrl-mtk-common` driver that describes MT8167 drive-strength encodings, per-pin drive registers, special pull-up/down fields, input-enable fields, Schmitt-trigger fields, GPIO/pinmux register offsets, and EINT characteristics.

## Important APIs/Data Structures

- `mt8167_drv_grp` defines three drive group classes shared with nearby MediaTek SoCs: 4-16 mA, 2-8 mA, and 2-16 mA encodings.
- `mt8167_pin_drv` maps pins to drive register offsets from `0xd00` through `0xd70` and to a drive group index.
- `mt8167_spec_pupd` lists pins with same-register PUPD/R0/R1 special pull fields, largely clustered around storage and bus-related pins.
- `mt8167_ies_set` maps pin ranges to input-enable bits.
- `mt8167_smt_set` maps pin ranges to Schmitt-trigger bits; it mostly mirrors IES ranges but uses the SMT register block.
- `mt8167_pinctrl_data` is the `struct mtk_pinctrl_devdata` passed to the common pinctrl implementation.
- `mt8167_pctrl_match` exposes the `mediatek,mt8167-pinctrl` compatible and exports a module device table.

## Control Flow

`mtk_pinctrl_init()` registers the platform driver at `arch_initcall`. When a matching device appears, `mtk_pctrl_common_probe` consumes `mt8167_pinctrl_data`. The common code uses the static arrays to calculate register addresses for pin direction, input/output values, mux mode, pulls, drive strength, IES, SMT, and EINT debounce. Special pulls go through `mtk_pctrl_spec_pull_set_samereg`, while IES/SMT range updates go through `mtk_pconf_spec_set_ies_smt_range`.

## Dependencies

The file includes OF, module, platform-device, pinctrl, and regmap headers, plus `dt-bindings/pinctrl/mt65xx.h`. Local dependencies are `pinctrl-mtk-common.h` and `pinctrl-mtk-mt8167.h`, which supplies `mtk_pins_mt8167`. It depends on common helpers `mtk_pctrl_common_probe`, `mtk_pctrl_spec_pull_set_samereg`, `mtk_pconf_spec_set_ies_smt_range`, and `mtk_eint_pm_ops`. Debounce timings use `debounce_time_mt6795`.

## Integration Points

The device tree compatible is `mediatek,mt8167-pinctrl`. Power-management integration is present through `.pm = pm_sleep_ptr(&mtk_eint_pm_ops)`. EINT metadata declares `port_mask = 7`, `ports = 6`, `ap_num = 169`, `db_cnt = 64`, and `debounce_time_mt6795`. Register offsets in `mt8167_pinctrl_data` put direction at `0x0000`, output at `0x0100`, input at `0x0200`, mux at `0x0300`, pull enable at `0x0500`, and pull select at `0x0600`.

## Risks

The SMT table contains a suspicious-looking entry for pins 34-39 at offset `0xA900`, while surrounding SMT offsets use `0xA00`, `0xA10`, `0xA20`, and `0xA30`; this may be intentional hardware layout or a typo and deserves hardware-manual confirmation before any modification. Special PUPD entries are sparse and must match the pin definitions in `pinctrl-mtk-mt8167.h`. EINT `ap_num = 169` is larger than the visible pin ranges handled by many tables, so EINT-to-pin mapping consistency is important. Any change to `type1_start = 125`/`type1_end = 125` can affect how the common core computes register addressing for the final pin class.

## Test/Build Signals

Build validation should compile this file with `pinctrl-mtk-common` and confirm `MODULE_DEVICE_TABLE` references are valid. Runtime signals are successful probe for `mediatek,mt8167-pinctrl`, suspend/resume EINT behavior through `mtk_eint_pm_ops`, and pinconf tests that cover ordinary pulls plus special PUPD pins such as 14-17, 68-73, and 104-120. Representative IES/SMT toggles should include the unusual pins 34-39 SMT range.
