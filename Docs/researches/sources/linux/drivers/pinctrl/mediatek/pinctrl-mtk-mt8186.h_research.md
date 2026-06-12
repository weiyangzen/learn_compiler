# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt8186.h

## Purpose

This header defines the MT8186 pin descriptor table for the MediaTek Paris pinctrl implementation. It describes 197 pins, `GPIO0` through `GPIO196`, with GPIO names, external interrupt mappings, drive groups, and alternate function strings for the SoC's pin multiplexing fabric.

## Important APIs/data structures

- `mtk_pins_mt8186[]` is a `static const struct mtk_pin_desc` array, making the SoC pin table read-only after initialization.
- Each pin is declared with `MTK_PIN()` and contains one `MTK_EINT_FUNCTION()`, one drive selector, and one or more `MTK_FUNCTION()` entries.
- Most pins use `DRV_GRP4`; the final 12 pins, `GPIO185` through `GPIO196`, use `DRV_FIXED` and expose only `MTK_FUNCTION(0, NULL)`.
- EINT mappings mostly track the GPIO number until the fixed tail, where `GPIO185` through `GPIO196` map to EINT 197 through 208.

## Control flow

The file is declarative. The common pinctrl driver indexes `mtk_pins_mt8186[]` to answer pinctrl core queries, configure mux values, and expose GPIO/EINT capabilities. For regular pins, a selected mux value maps to a function string such as I2S, SPI, UART, JTAG, PWM, MSDC, or debug monitor. For the fixed tail pins, the table intentionally provides no named GPIO or alternate function, indicating reserved or fixed-function pads that still have EINT metadata.

## Dependencies

The header includes `pinctrl-paris.h`, which provides the MediaTek pin descriptor type and the table-building macros. It also relies on drive-group constants `DRV_GRP4` and `DRV_FIXED` and on the common pinctrl code to interpret a `NULL` function name correctly for fixed tail pins.

## Integration points

The integration point is `mtk_pins_mt8186[]`, which the MT8186 pinctrl driver should bind into its SoC data. Device-tree pin states depend on the exact function strings in this array. EINT consumers depend on the `MTK_EINT_FUNCTION()` mapping embedded in each descriptor, including the separate EINT range used by the fixed pins.

## Risks

The table mixes full mux-capable pins with `DRV_FIXED` entries that have `NULL` function names. Any consumer that assumes every pin has a printable function name or a selectable GPIO function could mishandle the tail range. Manual function strings are part of the device-tree ABI in practice; renaming or misspelling one can break board pin states without a compiler error. The shifted EINT range for `GPIO185` onward needs explicit validation because it diverges from the otherwise simple numbering pattern.

## Test/build signals

Build coverage should include the MT8186 pinctrl object so `mtk_pins_mt8186[]`, `DRV_FIXED`, and `NULL` function entries are accepted by the common macros. Runtime validation should check that all 197 pins appear in pinctrl debug output, ordinary mux states apply for representative peripheral groups, fixed pins do not advertise invalid mux choices, and EINT requests for the `GPIO185`-`GPIO196` range resolve to EINT 197-208.
