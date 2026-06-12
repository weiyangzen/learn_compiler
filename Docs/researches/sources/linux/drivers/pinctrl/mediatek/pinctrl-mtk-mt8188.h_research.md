# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt8188.h

## Purpose

This header describes the MT8188 pin inventory for the MediaTek Paris pinctrl driver. It defines 190 pin descriptors, `GPIO0` through `GPIO189`, including mux alternatives for audio, SPI, UART, JTAG, display, storage, debug, and power-management related signals.

## Important APIs/data structures

- `mtk_pins_mt8188[]` is a `static const struct mtk_pin_desc` array.
- Each descriptor is built with `MTK_PIN()`, `MTK_EINT_FUNCTION()`, a drive group, and a list of `MTK_FUNCTION()` alternatives.
- Function names often carry direction or bank prefixes such as `B_`, `B0_`, `B1_`, `I0_`, `I1_`, and `O_`, which encode SoC signal naming from the hardware pinmux matrix.
- `GPIO0` through `GPIO176` use `DRV_GRP4`; `GPIO177` through `GPIO189` use `DRV_FIXED` and have only `MTK_FUNCTION(0, NULL)`.
- The fixed tail maps to EINT 212 through 224, after regular pins map through EINT 176.

## Control flow

This header contains only static data. During driver initialization, the MT8188 SoC pinctrl data references `mtk_pins_mt8188[]`; later pinctrl operations select mux values by consulting each pin's function list. The fixed tail entries participate in the pin table but do not provide selectable named functions, while the earlier entries expose rich alternate-function choices for board-level pin states.

## Dependencies

The direct dependency is `pinctrl-paris.h`, which defines the MediaTek Paris macros and descriptor types used by the table. The header also relies on common handling for `DRV_GRP4`, `DRV_FIXED`, and null function names in fixed descriptors.

## Integration points

The array is the SoC-specific pin metadata consumed by the MT8188 pinctrl driver. Device-tree pin states integrate through the function names in this file. EINT users integrate through the embedded EINT selector per pin, and board support depends on the fixed tail being represented consistently even though those pins have no public mux strings.

## Risks

The MT8188 naming convention is more complex than the older tables, so transcription mistakes in prefixes such as `I0_`, `I1_`, `O_`, `B0_`, or `B1_` can select the wrong hardware signal while still compiling. The fixed tail's EINT jump from the regular range to 212-224 is another manual mapping risk. The include guard's closing comment spells `__PINCTRL__MTK_MT8188_H` with a double underscore after `PINCTRL`; this is a comment-only issue but can confuse text-based audits.

## Test/build signals

The build should compile the MT8188 pinctrl driver with this header and produce no macro expansion or constness errors. Runtime checks should verify that 190 pins are registered, that representative prefixed function names can be selected from device tree, that fixed pins do not expose bogus mux options, and that EINT registration covers both the normal range and the `GPIO177`-`GPIO189` tail range.
