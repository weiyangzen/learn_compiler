# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt6797.h

## Purpose

This header defines the MT6797 pin descriptor table for the MediaTek Paris pinctrl framework. It provides `mtk_pins_mt6797[]`, a `static const struct mtk_pin_desc` array with 262 entries for GPIO pins 0 through 261.

The table is notable for declaring no external interrupt support for every pin. It covers camera CSI lane pins at the start, then a large mobile SoC mux surface including SPI, IRTX, clock monitor outputs, keypad, MSDC, audio I2S/PCM, MIPI, modem/connectivity debug, antenna and BPI buses, I2C, PWM, touch-panel aliases, and extensive JTAG/debug alternatives near the end.

## Important APIs and Data Structures

- `static const struct mtk_pin_desc mtk_pins_mt6797[]`: the MT6797 Paris pin descriptor array.
- `MTK_PIN(number, name, eint, drv_grp, functions...)`: defines each pin descriptor.
- `MTK_EINT_FUNCTION(NO_EINT_SUPPORT, NO_EINT_SUPPORT)`: used on all 262 entries, declaring that this table does not expose EINT-capable pins.
- `DRV_GRP3`: the only drive group used by the table.
- `MTK_FUNCTION(selector, name)`: maps mux selector values to string names. Selector `0` is always the GPIO name.

## Control Flow

There is no executable control flow. The file is compile-time pin metadata. Once included by a driver source, macro expansion produces a descriptor array that the Paris pinctrl core can use to enumerate pins and program mux/drive configuration.

The descriptors are sorted by GPIO number. The first 28 pins are mostly CSI lane signals with only GPIO and CSI alternate functions, while later ranges add increasingly dense peripheral and debug mux alternatives.

## Dependencies

- `"pinctrl-paris.h"` provides `struct mtk_pin_desc`, the descriptor macros, `DRV_GRP3`, and `NO_EINT_SUPPORT`.

No project files beyond the listed header were researched.

## Integration Points

`mtk_pins_mt6797[]` integrates with an MT6797 pinctrl registration path. Function names in the table are the contract for platform pinmux data, including `"CSI*"`, `"SPI*"`, `"IRTX_OUT"`, `"CLKM*"`, `"KPCOL*"`, `"KPROW*"`, `"MSDC*"`, `"I2S*"`, `"PCM*"`, `"MIPI*"`, `"CONN_*"`, `"MD_*"`, `"ANT_SEL*"`, `"BPI_BUS*"`, `"SCL*"`, `"SDA*"`, `"PWM_*"`, `"TP_GPIO*_AO"`, and multiple JTAG families.

Electrical integration is simple at the descriptor level because all entries use `DRV_GRP3`. Interrupt integration is also explicit: every pin declares `NO_EINT_SUPPORT`, so any interrupt behavior must come from some path outside these descriptors, not from this table.

## Risks

- All 262 entries lack EINT support. Adding interrupt mappings based only on GPIO numbering would be unsafe without hardware evidence.
- The file is large and selector-dense. Manual edits risk shifting mux selector values, especially around debug/JTAG alternatives that use high selector numbers.
- Early CSI pins have minimal alternate functions. Treating them like general-purpose peripheral pins could expose invalid mux options.
- Uniform `DRV_GRP3` makes the table simple, but a single mistaken drive-group change would introduce an exception that consumers and register calculations must handle.
- The table ends at GPIO261, so generated counts must preserve 262 entries exactly.

## Test and Build Signals

- The header has an SPDX tag, include guard, and Paris framework include.
- Static signals: 262 `MTK_PIN` entries, pin ids 0 through 261, 262 `NO_EINT_SUPPORT` EINT declarations, and 262 `DRV_GRP3` descriptors.
- Build validation requires a consumer compiled against `pinctrl-paris.h` with the expected macro and structure definitions.
- Runtime validation should focus on pin enumeration, GPIO mode, mux selection across CSI/storage/audio/I2C/debug groups, drive-strength behavior for `DRV_GRP3`, and negative testing that pins are not registered as EINT-capable through this descriptor table.
