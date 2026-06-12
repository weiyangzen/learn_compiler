# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt6779.h

## Purpose

This header defines the MT6779 pin table for the MediaTek Paris pinctrl framework. Its main artifact is `mtk_pins_mt6779[]`, a `static const struct mtk_pin_desc` array containing 210 entries for GPIO pins 0 through 209.

The table covers a mobile SoC pinmux surface with SPI, I2S/TDM/PCM audio, PMIC auxiliary I2C, touch-panel always-on aliases, modem hotplug interrupts, PWM, MSDC, keypad, antenna selection, baseband BPI, connectivity debug, SCP/SSPM/ADSP signals, JTAG/UDI/SPM debug, and several reserved tail descriptors.

## Important APIs and Data Structures

- `static const struct mtk_pin_desc mtk_pins_mt6779[]`: the complete MT6779 Paris pin descriptor array.
- `MTK_PIN(number, name, eint, drv_grp, functions...)`: defines each pin, its interrupt mapping, drive group, and mux functions.
- `MTK_EINT_FUNCTION(port, eint)`: records EINT mapping. Most descriptors use EINT bank `0` with concrete numbers, while a subset uses `NO_EINT_SUPPORT`.
- `DRV_GRP0` and `DRV_GRP4`: drive-strength group identifiers. This file uses 204 `DRV_GRP4` descriptors and 6 `DRV_GRP0` descriptors.
- `MTK_FUNCTION(selector, name)`: binds mux selector values to names. Some tail pins intentionally use `MTK_FUNCTION(0, NULL)`.

## Control Flow

This file is declarative and contains no runtime branches. The C preprocessor expands the macro calls into static descriptor initializers. Runtime pinctrl behavior comes from external driver code that registers this array with the Paris pinctrl implementation and later resolves pin ids, mux selector values, drive groups, and EINT mappings from it.

The descriptors are ordered by pin id from GPIO0 to GPIO209. The last seven pins, GPIO203 through GPIO209, have EINT metadata and drive groups but a `NULL` function name at selector 0, indicating placeholder or reserved descriptors that still occupy pin numbers.

## Dependencies

- `"pinctrl-paris.h"` supplies `struct mtk_pin_desc`, all descriptor macros, drive group constants, and `NO_EINT_SUPPORT`.

No other source files were examined for this report.

## Integration Points

`mtk_pins_mt6779[]` integrates with MT6779 pinctrl registration data. Its mux labels support platform configuration for names such as `"SPI6_*"`, `"SPI7_*"`, `"I2S*"`, `"TDM_*"`, `"PCM1_*"`, `"PWM_*"`, `"MSDC1_*"`, `"KPCOL*"`, `"KPROW*"`, `"ANT_SEL*"`, `"BPI_BUS*"`, `"SCL*"`, `"SDA*"`, `"CONN_*"`, `"SCP_*"`, and `"SSPM_*"`.

Interrupt integration is encoded per descriptor. GPIO0 through much of the table map to EINT bank `0` values, while some pins have no EINT support. The reserved tail still maps GPIO203 through GPIO209 to EINT numbers 187 through 194 except for a numbering gap at 192, so consumers can potentially use interrupt metadata even when no mux function label is present.

## Risks

- `MTK_FUNCTION(0, NULL)` on GPIO203 through GPIO209 is unusual and must be preserved if it reflects reserved pins. Replacing those with generated GPIO strings could change exposed pin names.
- The include guard close comment uses `__PINCTRL-MTK-MT6779_H`, which differs from the actual guard macro `__PINCTRL_MTK_MT6779_H`. This is harmless to compilation but can mislead reviewers or scripted checks that compare comments.
- Function selector names are dense and reused across subsystems. Selector mistakes can reroute audio, storage, modem, connectivity, or debug signals.
- EINT values are not a simple one-to-one continuation at the end; table consumers must rely on explicit `MTK_EINT_FUNCTION` values.
- Drive group errors would compile but could produce board-level electrical failures.

## Test and Build Signals

- The header has an SPDX tag, a conventional guard macro, and a single Paris framework include.
- Static signals: 210 `MTK_PIN` entries, 204 `DRV_GRP4` and 6 `DRV_GRP0` descriptors, 16 entries using `NO_EINT_SUPPORT`, and 7 `MTK_FUNCTION(0, NULL)` descriptors.
- Compilation of a consumer validates macro signatures and the `const struct mtk_pin_desc` initializer layout.
- Runtime validation should exercise representative muxes for SPI, MSDC, I2C, audio, keypad, and debug pins, plus EINT delivery on mapped pins and behavior of reserved GPIO203 through GPIO209 descriptors.
