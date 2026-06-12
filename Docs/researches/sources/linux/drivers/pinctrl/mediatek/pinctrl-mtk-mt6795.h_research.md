# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt6795.h

## Purpose

This header defines the MT6795 pin descriptor table for the MediaTek Paris pinctrl framework. It provides `mtk_pins_mt6795[]`, a `static const struct mtk_pin_desc` array with 197 entries for GPIO pins 0 through 196.

The table spans IRDA, I2S and PCM audio, USB sideband, SIM, camera clocks, BPI baseband buses, MSDC storage, I2C, DPI display, NAND-like NLD/NCE/NRN signals, UART, SPI, PWM, TDD/LTE/AP debug and JTAG functions, SRCLKEN lines, watchdog, and trailing audio pins.

## Important APIs and Data Structures

- `static const struct mtk_pin_desc mtk_pins_mt6795[]`: the MT6795 Paris pin descriptor array.
- `MTK_PIN(number, name, eint, drv_grp, functions...)`: defines each pin descriptor.
- `MTK_EINT_FUNCTION(port, eint)`: maps each pin to EINT bank `0` and a concrete EINT number in this file.
- `DRV_GRP0`, `DRV_GRP2`, `DRV_GRP4`, and `DRV_FIXED`: drive-strength categories. The table uses a mix of groups, including fixed-drive I2C pins.
- `MTK_FUNCTION(selector, name)`: assigns mux names to numeric selector values. Selector `0` is consistently the GPIO function.

## Control Flow

This header contains no procedural control flow. The macro calls produce a static descriptor array at compile time. The runtime pinctrl driver can then use the array to enumerate pins, select functions, configure drive group behavior, and resolve EINT mappings.

The table is arranged in ascending GPIO order. It includes some sparse mux-selector slots and a few fixed-drive pins, but no `NO_EINT_SUPPORT` markers were present in this file.

## Dependencies

- `"pinctrl-paris.h"` provides the descriptor type, macros, drive group constants, and EINT helper definitions.

No files outside the listed source were researched for this report.

## Integration Points

`mtk_pins_mt6795[]` is the MT6795 data source for Paris-style pinctrl registration. Its function strings connect platform pinmux descriptions to hardware selectors for `"IRDA_*"`, `"I2S*"`, `"PCM1_*"`, `"SIM*"`, `"CMMCLK"`, `"BPI_BUS*"`, `"MSDC*"`, `"SDA*"`, `"SCL*"`, `"DPI_*"`, `"NLD*"`, `"SPI_*"`, `"PWM*"`, `"TDD_*"`, `"LTE_*"`, `"SRCLKEN*"`, and `"WATCHDOG_AO"` functions.

Drive configuration integration is more varied than in some other files in this group: the file includes `DRV_GRP0`, `DRV_GRP2`, `DRV_GRP4`, and `DRV_FIXED`, with `DRV_FIXED` used on the fixed-drive I2C-style pins such as GPIO43 through GPIO46 and GPIO136 through GPIO137.

## Risks

- Because every entry has a concrete EINT mapping, an incorrect assumption that some pins lack interrupt support would reduce exposed functionality.
- `DRV_FIXED` pins are special. Treating them like normal drive-group pins could make unsupported drive-strength configuration appear available.
- The table combines display, storage, modem, debug, and audio muxing. Function name or selector mistakes can create hard-to-diagnose board-level conflicts.
- Some selector positions are intentionally absent. Compacting selector values would change hardware mux encodings.
- The file has 197 entries ending at GPIO196; downstream code must not infer a round-number GPIO count.

## Test and Build Signals

- The header has an SPDX tag, include guard, and one Paris framework include.
- Static signals: 197 `MTK_PIN` entries, pin ids 0 through 196, no visible `NO_EINT_SUPPORT` EINT mappings, and mixed drive categories including 54 `DRV_GRP0`, 91 `DRV_GRP2`, 46 `DRV_GRP4`, plus 6 `DRV_FIXED` descriptors.
- A kernel build of a consumer validates macro arity, drive group symbols, and `const struct mtk_pin_desc` layout.
- Runtime validation should cover EINT delivery, fixed-drive behavior on I2C pins, mux selection for storage/display/audio/modem/debug functions, and GPIO fallback mode for all pins.
