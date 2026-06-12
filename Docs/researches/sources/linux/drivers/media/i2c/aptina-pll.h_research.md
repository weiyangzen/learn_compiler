# Research: sources/linux/drivers/media/i2c/aptina-pll.h

## Purpose
This header declares the small Aptina PLL helper API used by sensor drivers to calculate PLL divider and multiplier settings from an external clock and desired pixel clock.

## Important APIs/data structures
- `struct aptina_pll` carries the input `ext_clock` and `pix_clock` and receives output values `n`, `m`, and `p1`.
- `struct aptina_pll_limits` describes minimum and maximum external, internal, output, and pixel clocks plus legal `n`, `m`, and `p1` ranges.
- `aptina_pll_calculate()` is declared for callers and implemented/exported in `aptina-pll.c`.
- `struct device` is forward-declared so callers can pass a device for logging without forcing device-header inclusion through this header.

## Control flow
The header itself has no runtime control flow. Sensor drivers fill the input and limit structures, call `aptina_pll_calculate()`, and then use the returned divider and multiplier fields to configure hardware.

## Dependencies
The header has include guards and no external includes. It depends only on basic C type support for `unsigned int` and on callers including Linux device definitions where a concrete `struct device` is needed.

## Integration points
It is included by `aptina-pll.c` and by any media I2C sensor driver that wants the shared Aptina PLL calculation instead of embedding local search logic. The structure layout is the in-kernel contract between helper and caller.

## Risks
The units are implicit Hertz-like integer frequencies, so callers must be consistent. Limits are trusted by the calculator; invalid zero or inverted ranges can cause `-EINVAL` or poor candidate selection. Since the output fields are written in the same structure as inputs, callers should initialize the whole structure before use.

## Test/build signals
Build validation is any caller compiling with this declaration and linking against `aptina_pll_calculate`. Runtime validation comes from sensor modes obtaining legal `n`, `m`, and `p1` values and producing expected frame timings.
