# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt8183.h

## Purpose

This header provides the MT8183 SoC pin descriptor table consumed by the MediaTek Paris pinctrl driver. It enumerates 192 pins, `GPIO0` through `GPIO191`, and records each pin's GPIO identity, external interrupt selector, drive-strength group, and supported alternate mux functions.

## Important APIs/data structures

- `mtk_pins_mt8183[]` is a `static struct mtk_pin_desc` array. Unlike the newer headers in this group, it is not declared `const`.
- Each `MTK_PIN()` entry gives the pin number, pin name, `MTK_EINT_FUNCTION()` mapping, drive group, and a null-terminated list of `MTK_FUNCTION()` mux choices.
- `MTK_EINT_FUNCTION(0, n)` is used throughout, but the final pins are not strictly one-to-one with GPIO number: after `GPIO170`, EINT numbers jump to 184-192 and then back through 171-183.
- `DRV_GRP4` is used for every pin, so this file does not distinguish fixed-drive pins or special SIM-style drive groups.

## Control flow

There is no executable control flow in this header. Its data is compiled into the MT8183 pinctrl driver, which can then expose pin names, GPIO numbering, EINT wiring, and mux alternatives through the common MediaTek pinctrl operations. At runtime, pinctrl and GPIO requests select entries from `mtk_pins_mt8183[]`; mux selection is resolved by matching a requested function name and mux value from each pin's `MTK_FUNCTION()` list.

## Dependencies

The only direct include is `pinctrl-paris.h`, which supplies `struct mtk_pin_desc` and the `MTK_PIN`, `MTK_EINT_FUNCTION`, and `MTK_FUNCTION` macros used by every entry. The table also depends on drive-group constants such as `DRV_GRP4` being defined by the MediaTek pinctrl support code included through that header.

## Integration points

The exported integration surface is the `mtk_pins_mt8183[]` symbol. The matching MT8183 pinctrl implementation is expected to reference this array when building the SoC's pinctrl data, pin count, and device-tree visible mux map. Board device trees ultimately rely on these function strings, such as SPI, I2S, UART, JTAG, MSDC, DPI, DSI, and debug monitor names, to select valid alternate functions.

## Risks

The table is dense and manually enumerated, so an off-by-one pin number, incorrect function value, or mismatched EINT number would compile cleanly but misroute a board signal. The non-linear EINT numbering near the tail is especially risky because it cannot be validated by a simple GPIO-number equals EINT-number assumption. Because every pin uses `DRV_GRP4`, any pin that should have special drive behavior would depend on separate SoC data outside this header or would be incorrectly modeled here.

## Test/build signals

The primary build signal is successful compilation of the MT8183 pinctrl driver that includes this header and references `mtk_pins_mt8183[]`. Useful runtime signals include pinctrl debugfs output showing all 192 pins, successful muxing of representative early, middle, and tail GPIOs, EINT testing around the non-linear tail mappings, and board boot logs without unknown function-name failures from pinctrl device-tree states.
