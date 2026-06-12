# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt6397.h

## Purpose

This header defines the MT6397 pin descriptor table used by the MediaTek pinctrl support for the MT6397 PMIC/companion chip. It contains `mtk_pins_mt6397[]`, a 41-entry `struct mtk_desc_pin` array covering pins 0 through 40.

The pin set is much smaller than the application-processor SoC tables in this work item. It describes PMIC-facing signals such as interrupt, source voltage/clock enable lines, wrapper event, SPI, audio, keypad rows/columns, I2C-style SDA/SCL lines, HDMI sideband pins, hotplug, and CEC.

## Important APIs and Data Structures

- `static const struct mtk_desc_pin mtk_pins_mt6397[]`: the MT6397 pin descriptor table.
- `PINCTRL_PIN(number, name)`: assigns the Linux pinctrl id and visible pin name.
- `MTK_PIN(...)`: creates a `struct mtk_desc_pin` initializer, including package ball and SoC name.
- `MTK_EINT_FUNCTION(port, eint)`: records whether a pin maps to an external interrupt. Some pins use `NO_EINT_SUPPORT`; keypad/I2C-related pins map through EINT bank `2`.
- `MTK_FUNCTION(selector, name)`: names mux functions. Selector `0` is GPIO for every entry.

Unlike the MT2712 file, MT6397 entries include package ball strings such as `"N2"`, `"M4"`, `"F3"`, and `"J9"` before the `"mt6397"` SoC label.

## Control Flow

This file has no executable branches or functions. Its control behavior is declarative: including code receives a statically initialized descriptor table after macro expansion. The pinctrl core can then enumerate pins, switch mux selectors, and map interrupt-capable pins based on the table contents.

The table order follows increasing pin numbers from `INT` at pin 0 to `CEC` at pin 40. Because the descriptors are indexed data, keeping numeric order and pin names synchronized is part of the file's functional contract.

## Dependencies

- `<linux/pinctrl/pinctrl.h>` for generic pinctrl declarations and `PINCTRL_PIN`.
- `"pinctrl-mtk-common.h"` for `struct mtk_desc_pin`, `MTK_PIN`, `MTK_EINT_FUNCTION`, `MTK_FUNCTION`, and `NO_EINT_SUPPORT`.

No other project files were inspected for this report.

## Integration Points

`mtk_pins_mt6397[]` is the table that a MT6397 pinctrl driver source can include when registering the chip's pin controller. Its mux names connect the pinctrl layer to platform configuration for functions including `"INT"`, `"SRCVOLTEN"`, `"SRCLKEN_PERI"`, `"SPI_CLK"`, `"AUD_CLK"`, keypad `"COL*"`/`"ROW*"`, `"SDA*"`/`"SCL*"`, `"HDMISD"`, `"HDMISCK"`, `"HTPLG"`, and `"CEC"`.

The EINT integration is partial. Pins 0 through 11 and 37 through 40 explicitly declare no EINT support, while pins 12 through 36 map to EINT numbers through bank `2`. Several pins also expose function labels like `"EINT10_1X"`, aligning mux-visible interrupt functions with the descriptor-level EINT mapping.

## Risks

- This table mixes PMIC control, keypad matrix, I2C, HDMI, and test functions. A wrong selector can affect power control or external display behavior, not just GPIO.
- Package ball labels are present and can become stale if copied from a different package variant.
- EINT numbering wraps in the later SDA/SCL block: pins 34 through 36 map to EINT 0 through 2, while earlier row/column pins map through higher EINT numbers. That pattern must not be "normalized" without hardware evidence.
- Test input/output mux functions at selectors 6 and 7 are pervasive. Removing or renaming them could break factory or validation configurations even if normal board configurations do not use them.

## Test and Build Signals

- The header has a valid include guard and SPDX tag.
- Static signals from the file: 41 `MTK_PIN` entries, first pin `PINCTRL_PIN(0, "INT")`, last pin `PINCTRL_PIN(40, "CEC")`, and 16 `NO_EINT_SUPPORT` descriptors.
- Build validation requires a consumer compiled with `pinctrl-mtk-common.h` macro definitions matching this initializer format.
- Runtime validation would be board-specific: pin enumeration, GPIO mode, keypad row/column muxing, PMIC SPI/audio lines, EINT delivery for pins 12 through 36, and HDMI sideband pin states.
