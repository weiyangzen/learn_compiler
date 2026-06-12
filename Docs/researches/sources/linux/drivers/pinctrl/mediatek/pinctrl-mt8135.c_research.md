# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt8135.c

## Purpose

This file defines the MediaTek MT8135 pin controller platform driver and its SoC-specific register maps. It uses the older `pinctrl-mtk-common` framework, but unlike the simpler table-only files it also implements a custom special pull setter for pins whose pull direction and resistor selection are split across PUPD, R0, and R1 registers.

## Important APIs/Data Structures

- Register base macros such as `DRV_BASE1`, `DRV_BASE2`, `PUPD_BASE1`, `PUPD_BASE2`, `R0_BASE1`, `R1_BASE1`, and `R1_BASE2` make the drive and special-pull tables readable.
- `struct mtk_spec_pull_set` stores a pin number plus PUPD, R0, and R1 offsets/bits.
- `SPEC_PULL()` initializes `mtk_spec_pull_set` entries.
- `mt8135_drv_grp` defines four drive-strength group encodings, including a 4-32 mA class.
- `mt8135_pin_drv` maps pins to drive registers and group classes.
- `spec_pupd` lists pins that need special PUPD/R0/R1 handling.
- `spec_pull_set()` is the local callback assigned to `mt8135_pinctrl_data.spec_pull_set`.
- `mt8135_pinctrl_data` supplies all MT8135 register offsets, type ranges, EINT metadata, drive tables, and the custom pull callback to the common core.

## Control Flow

`mtk_pinctrl_init()` registers the platform driver during `arch_initcall`. Device tree compatible `mediatek,mt8135-pinctrl` selects `mt8135_pinctrl_data`, then `mtk_pctrl_common_probe` initializes the controller. For normal pin operations, common code reads offsets from `mt8135_pinctrl_data`. When a pin configuration request needs special pull handling, the common core calls `spec_pull_set()`. That function searches `spec_pupd` for the pin, writes the PUPD set/reset register chosen by `isup`, computes aligned set/reset addresses for R0 and R1, and writes bit values according to `MTK_PUPD_SET_R1R0_00`, `_01`, `_10`, or `_11`.

## Dependencies

The file depends on Linux init, platform-device, OF, pinctrl, and regmap headers, plus `dt-bindings/pinctrl/mt65xx.h`. Local dependencies are `pinctrl-mtk-common.h` and `pinctrl-mtk-mt8135.h`. The special pull callback uses `regmap_write()`, `ARRAY_SIZE()`, `devdata->port_align`, and `MTK_PUPD_SET_R1R0_*` constants from the shared pinctrl binding/common layer. Debounce timing comes from `debounce_time_mt2701`.

## Integration Points

The device tree compatible is `mediatek,mt8135-pinctrl`. The driver integrates with the common MediaTek pinctrl core through `.probe = mtk_pctrl_common_probe` and with EINT through `.eint_hw`: `port_mask = 7`, `ports = 6`, `ap_num = 192`, `db_cnt = 16`, and `debounce_time_mt2701`. The custom `spec_pull_set` callback is the file's most important integration hook because it changes how advanced pull configuration reaches hardware.

## Risks

`spec_pull_set()` returns `-EINVAL` when a pin is absent from `spec_pupd` or when an unsupported R1/R0 encoding is requested; callers must tolerate that and fall back only where appropriate. Register alignment depends on `devdata->port_align`, so changing `port_align = 4` would alter all special pull writes. The sparse drive table skips many pin numbers, which is expected for SoC-specific capabilities but makes pin/header drift risky. `ap_num = 192` differs from the highest pin numbers present in the drive and pull tables, so EINT numbering must be checked against the header and hardware manual when modifying.

## Test/Build Signals

Build signals include successful compilation of the local `struct mtk_spec_pull_set` callback against the common framework and availability of `mtk_pins_mt8135`. Runtime signals are successful probe for `mediatek,mt8135-pinctrl`, valid GPIO/pinmux operations, and verified special pull behavior for pins in `spec_pupd`, especially low-numbered pins and high-numbered pins 197-202. Tests should exercise all four `MTK_PUPD_SET_R1R0_*` cases because they write different set/reset combinations.
