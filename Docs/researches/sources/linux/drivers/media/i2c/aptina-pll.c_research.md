# Research: sources/linux/drivers/media/i2c/aptina-pll.c

## Purpose
This file provides an exported helper, `aptina_pll_calculate()`, for selecting Aptina sensor PLL divider and multiplier values that produce a requested pixel clock while respecting sensor-specific frequency and divider limits.

## Important APIs/data structures
- `aptina_pll_calculate(struct device *dev, const struct aptina_pll_limits *limits, struct aptina_pll *pll)` is the only public function.
- Input fields in `struct aptina_pll` are `ext_clock` and `pix_clock`; output fields are `n`, `m`, and `p1`.
- `struct aptina_pll_limits` supplies allowed external clock, internal clock, output clock, pixel clock, and `n`/`m`/`p1` ranges.
- The implementation uses `gcd()`, `DIV_ROUND_UP()`, `roundup()`, `min()`, and `max()` to reduce the clock ratio and constrain candidate values.

## Control flow
The function first validates external and pixel clocks. It reduces `pix_clock / ext_clock` into the smallest multiplier and combined divisor, computes the allowed multiplier-factor range, rejects impossible ranges, then searches downward through even `p1` values. For each `p1`, it computes the valid multiplier-factor stride using `p1 / gcd(div, p1)`, intersects it with internal-clock limits, and selects the first valid lower-bound factor. On success it writes `pll->n`, scales `pll->m`, sets `pll->p1`, and returns zero.

## Dependencies
The file depends on `<linux/device.h>` for diagnostics, `<linux/gcd.h>` for ratio reduction, `<linux/kernel.h>` for math helpers, `<linux/module.h>` for export/module metadata, and `aptina-pll.h` for the public structures.

## Integration points
Aptina or ON Semiconductor sensor drivers can populate `struct aptina_pll` and `struct aptina_pll_limits`, call this exported GPL symbol, then program the returned `N`, `M`, and `P1` values into sensor registers. Diagnostic output is tied to the caller's `struct device`.

## Risks
The search assumes `p1` must be even and explicitly rejects a zero `p1_min`. Several range calculations multiply clock and divider values in `unsigned int`, so callers should supply realistic sensor limits to avoid overflow. The algorithm mutates `pll->m` from the reduced ratio into the final multiplier, so callers must not expect the input ratio to be preserved after a failed partial search.

## Test/build signals
Build signals include successful module compilation and resolution of the exported GPL symbol for sensor drivers. Runtime signals are `aptina_pll_calculate()` returning zero for known sensor modes, debug logs showing valid `N`, `M`, and `P1`, and a programmed sensor producing the requested pixel clock without PLL range errors.
