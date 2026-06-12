# Research: sources/linux/drivers/clk/berlin/berlin2-pll.h

## Purpose
Declares the SoC-specific mapping data needed by the Berlin2 PLL helper and the registration function that consumes it.

## Important APIs/Data Structures
- `struct berlin2_pll_map` with `vcodiv[16]`, `mult`, and bit shifts for feedback, reference, and divider-select fields.
- `berlin2_pll_register()`

## Control Flow
This header does not execute logic. SoC files fill a `berlin2_pll_map` and hand it to `berlin2_pll_register()` to create a read-only PLL clock.

## Dependencies
- Consumed by `berlin2-pll.c`, `bg2.c`, and `bg2q.c`.

## Integration Points
- Separates family-specific encoding (`vcodiv[]`, `mult`, shifts) from the common recalc implementation.

## Risks
- The `vcodiv[]` table is positional and can legally contain zeros, which the implementation later interprets as warnings plus fallback behavior.
- The API exposes no versioning or validation hooks.

## Test/Build Signals
- Build-time compatibility with the helper implementation is the only signal here.
- No tests or assertions are present.
