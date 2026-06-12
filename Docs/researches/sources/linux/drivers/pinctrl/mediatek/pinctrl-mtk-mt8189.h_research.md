# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt8189.h

## Purpose

This header supplies MT8189 pinctrl metadata for the MediaTek Paris driver. It defines the main 211-entry pin descriptor table for `GPIO0` through `GPIO210` and also provides a separate EINT pin mapping table for `GPIO0` through `GPIO209`.

## Important APIs/data structures

- `mtk_pins_mt8189[]` is a `static const struct mtk_pin_desc` array describing pin names, mux functions, EINT selectors, and drive groups.
- `eint_pins_mt8189[]` is a `static struct mtk_eint_pin` array built with `MTK_EINT_PIN()` entries. It maps GPIO numbers to EINT controller instance, per-instance index, and debounce support.
- Most descriptor entries use `DRV_GRP4`; `GPIO183` through `GPIO210` use `DRV_FIXED` and only expose `MTK_FUNCTION(0, NULL)`.
- `GPIO182` is a named `DRV_GRP4` pin with `DDR_PAD_RRESETB` and `MTK_EINT_FUNCTION(0, NO_EINT_SUPPORT)`, making it distinct from both normal EINT pins and the fixed tail.
- The separate EINT table has sparse instance distribution across instances 0 through 4 and includes debounce flags that are not visible in the simple pin descriptor EINT field.

## Control flow

The main table is consumed like other MediaTek Paris pin tables: pinctrl operations index descriptors, expose function strings, and apply mux values. MT8189 adds a second data path for EINT handling: the driver can use `eint_pins_mt8189[]` to translate a logical GPIO/EINT pin into an EINT controller instance and debounce-capability tuple. That separate table carries richer EINT topology than `MTK_EINT_FUNCTION()` alone.

## Dependencies

The header includes `pinctrl-paris.h`, which provides the pin descriptor and EINT pin macros. It depends on common MediaTek constants for `DRV_GRP4`, `DRV_FIXED`, and `NO_EINT_SUPPORT`, plus common EINT handling capable of consuming a `struct mtk_eint_pin` table.

## Integration points

`mtk_pins_mt8189[]` integrates with the SoC pinctrl driver as the authoritative pin and mux list. `eint_pins_mt8189[]` integrates with the EINT registration path to describe multi-instance interrupt routing and debounce availability. Board device trees depend on the function strings for interfaces such as SPIM, I2S, UART, VADSP, antenna selection, debug monitor, MSDC, and SPMI.

## Risks

This file has two correlated EINT representations, so mismatches between `MTK_EINT_FUNCTION()` entries and `eint_pins_mt8189[]` can produce subtle interrupt routing bugs. The fixed tail begins at `GPIO183`, but `GPIO182` is not fixed and has explicit no-EINT support; treating the tail as starting one pin earlier would be wrong. `eint_pins_mt8189[]` stops at `GPIO209` while the pin descriptor table includes `GPIO210`, so code must not assume equal array coverage without checking the SoC data wiring.

## Test/build signals

Build validation should compile the MT8189 pinctrl driver and ensure both `mtk_pins_mt8189[]` and `eint_pins_mt8189[]` match the expected SoC data fields. Runtime validation should confirm 211 pins are visible, EINT registration covers the multi-instance mapping through `GPIO209`, debounce flags match hardware expectations, `GPIO182` reports no EINT support, and fixed pins `GPIO183` through `GPIO210` do not advertise selectable mux functions.
