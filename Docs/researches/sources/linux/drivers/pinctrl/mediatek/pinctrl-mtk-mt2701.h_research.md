# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-mt2701.h

## Purpose

`pinctrl-mtk-mt2701.h` is the legacy MT2701 pin descriptor table. It enumerates MT2701 pins, their Linux pin names/numbers, their EINT mux and EINT line mappings, and each pin's supported mux functions for use by the legacy MediaTek pinctrl common driver.

## Important APIs/data structures

- The file includes `pinctrl-mtk-common.h`, so all pin entries are built as `struct mtk_desc_pin`.
- `mtk_pins_mt2701[]` is a static constant array of `MTK_PIN()` entries.
- Each entry wraps a `PINCTRL_PIN(number, "name")`, an `MTK_EINT_FUNCTION(eintmux, eintnum)`, and a sentinel-terminated list of `MTK_FUNCTION(muxval, "function")` descriptors.
- Function mux values commonly range from GPIO mode `0` through peripheral/debug modes up to `7`.
- EINT-capable pins use mux 0 and explicit EINT numbers; pins without interrupt support use `NO_EINT_SUPPORT` for both EINT mux and EINT number.
- The table covers low-numbered always-on and peripheral pins, large RAM buffer ranges, multimedia/audio/display/storage interfaces, and high-numbered Ethernet switch/JTAG/USB pins through pin 279.

## Control flow

This header has no executable control flow. It is included by the MT2701 pinctrl driver, which passes `mtk_pins_mt2701` and its array size in `struct mtk_pinctrl_devdata`. The legacy common core then builds one pinctrl group per entry, validates requested mux functions by scanning each pin's `MTK_FUNCTION()` list, programs the chosen mux value through common register offsets, and maps EINT numbers back to pins by scanning the `eint` metadata.

## Dependencies

The descriptor table depends on the legacy common header's macro definitions and on Linux pinctrl pin descriptor macros. It is intended for the legacy `pinctrl-mtk-common.c` data model, not the newer common-v2 `struct mtk_pin_desc` model. The actual runtime behavior depends on the C driver that supplies register offsets, drive tables, pull tables, and EINT hardware data alongside this pin list.

## Integration points

The integration boundary is the `mtk_pins_mt2701[]` symbol consumed by the MT2701 platform driver. Device-tree pinctrl states encode the numeric pin and function; the common core validates those requests against the function lists in this table. GPIO consumers rely on the `GPIO<n>` function entries, while interrupt consumers rely on the EINT number mappings. Peripheral consumers select function names represented here, including PWRAP SPI, UART, I2S/PCM, SPI, I2C, MSDC, HDMI, RAM buffer, Ethernet switch, JTAG, and debug monitor functions.

## Risks

- The array is large and hand-authored; the main risk is mismatched pin number, pin name, mux value, or function name relative to the MT2701 datasheet.
- EINT mappings are sparse and non-monotonic near the high pins, so interrupt validation should not assume pin number equals EINT number.
- The common driver trusts each pin's function list; a missing GPIO function prevents GPIO request enable for that pin.
- Duplicate or swapped function names at different mux values can make DT pinmux states select the wrong hardware path while still passing validation.
- Because the table is a header with `static const` data, each including translation unit gets its own copy; it should be included only where intended.

## Test/build signals

Build coverage should compile the MT2701 pinctrl driver that includes this header and references `mtk_pins_mt2701`. Runtime validation should inspect pinctrl group/function enumeration, request GPIO mode for representative pins, apply mux states for major interfaces, verify unsupported `NO_EINT_SUPPORT` pins reject IRQ mapping, verify EINT-capable pins map to the expected EINT lines, and test high-numbered Ethernet/JTAG/USB pins to catch table tail mistakes.
