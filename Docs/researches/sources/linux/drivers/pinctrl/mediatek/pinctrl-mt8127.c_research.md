# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt8127.c

## Purpose

This file defines the MediaTek MT8127 SoC pin controller data and registers it as a platform driver. It is a table-driven driver built on `pinctrl-mtk-common.h`; the file itself does not implement generic pinctrl logic, but supplies MT8127-specific pin lists, register offsets, drive-strength groups, special pull-up/down definitions, input-enable mappings, Schmitt-trigger mappings, and external interrupt metadata.

## Important APIs/Data Structures

- `mt8127_drv_grp` describes three drive-strength classes using `MTK_DRV_GRP`, covering 4-16 mA, 2-8 mA, and 2-16 mA encodings.
- `mt8127_pin_drv` maps selected pin numbers to drive-strength register offsets, bit positions, and drive group classes through `MTK_PIN_DRV_GRP`.
- `mt8127_spec_pupd` maps special pull configuration pins, especially keypad, EINT, and MSDC pins, through `MTK_PIN_PUPD_SPEC_SR`.
- `mt8127_ies_set` and `mt8127_smt_set` map pin ranges to input-enable and Schmitt-trigger register bits through `MTK_PIN_IES_SMT_SPEC`.
- `mt8127_pinctrl_data` is the central `struct mtk_pinctrl_devdata` consumed by the common MediaTek pinctrl core.
- `mt8127_pctrl_match` binds compatible string `mediatek,mt8127-pinctrl` to `mt8127_pinctrl_data`.

## Control Flow

At early init, `mtk_pinctrl_init()` registers `mtk_pinctrl_driver` via `platform_driver_register()`. Device tree matching selects `mt8127_pinctrl_data`, and `.probe = mtk_pctrl_common_probe` lets the common MediaTek pinctrl implementation create the pinctrl, GPIO, pin configuration, and EINT integration from the tables. Runtime operations are indirect: pinmux, GPIO direction/value, pull, drive, IES, and SMT requests flow through common helper callbacks using this file's offsets and ranges.

## Dependencies

The file depends on Linux platform-device, OF, pinctrl, and regmap headers, plus `dt-bindings/pinctrl/mt65xx.h`. Local dependencies are `pinctrl-mtk-common.h` for the table formats/helpers and `pinctrl-mtk-mt8127.h` for `mtk_pins_mt8127`. It also references common debounce data `debounce_time_mt2701` and common callbacks `mtk_pctrl_spec_pull_set_samereg` and `mtk_pconf_spec_set_ies_smt_range`.

## Integration Points

The driver integrates with device tree through `mediatek,mt8127-pinctrl`, with the common MediaTek pinctrl core through `struct mtk_pinctrl_devdata`, with regmap-backed register writes through the common helpers, and with the EINT subsystem via `.eint_hw` settings: `port_mask = 7`, `ports = 6`, `ap_num = 143`, `db_cnt = 16`, and `debounce_time_mt2701`.

## Risks

The main risk is table accuracy. Incorrect register offsets or bit positions in drive, pull, IES, or SMT tables can silently misconfigure hardware pins. Special pull entries are sparse, so unsupported pins rely on generic pull registers; missing or misplaced special entries can break keypad, EINT, or MSDC behavior. `type1_start` and `type1_end` are both 143, which makes boundary mistakes around the final pin especially sensitive. The EINT `ap_num` must remain aligned with the pin list in `pinctrl-mtk-mt8127.h`.

## Test/Build Signals

Compile coverage should include this driver with the MediaTek pinctrl common code and the MT8127 pin definition header. Useful runtime signals are successful probe for `mediatek,mt8127-pinctrl`, correct registration of 143 AP EINT lines, and functional pinmux/pinconf operations for representative GPIO, keypad, EINT, and MSDC pins. A build failure around missing debounce symbols or `mtk_pins_mt8127` would indicate dependency drift in adjacent files.
