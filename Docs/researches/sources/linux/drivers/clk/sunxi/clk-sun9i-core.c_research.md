# Research: sources/linux/drivers/clk/sunxi/clk-sun9i-core.c

## Purpose
Provides several Sun9i/A80 core clock types using the shared Sunxi factors framework: PLL4, GT bus, AHB, APB0, and APB1. Each clock has a dedicated factor-calculation routine encoding the SoC-specific rate formula.

## Important APIs/data structures
- Factor getters:
  - `sun9i_a80_get_pll4_factors()`
  - `sun9i_a80_get_gt_factors()`
  - `sun9i_a80_get_ahb_factors()`
  - `sun9i_a80_get_apb1_factors()`
- `clk_factors_config` instances describing bitfield layouts.
- `factors_data` instances binding mux bits, tables, getters, and enable semantics.
- `sunxi_factors_register()` / `sunxi_factors_register_critical()`.

## Control flow
Each compatible string has a small setup function that maps the register block and hands the corresponding `factors_data` plus spinlock to the generic factors registration helper. The distinct control logic is in the rate getters: PLL4 normalizes to 6/12/24 MHz steps using `n`, `m`, and `p`; GT chooses a divide-by-1..4; AHB chooses a power-of-two shift; APB0 reuses the AHB logic with a different mux mask; APB1 computes combined `m` and `p` fields for a larger overall divide range.

## Dependencies
- Shared Sunxi factors implementation from `clk-factors.h`.
- OF mapping and `CLK_OF_DECLARE`.
- `order_base_2()` and generic kernel arithmetic helpers.

## Integration points
- Compatible strings:
  - `allwinner,sun9i-a80-pll4-clk`
  - `allwinner,sun9i-a80-gt-clk`
  - `allwinner,sun9i-a80-ahb-clk`
  - `allwinner,sun9i-a80-apb0-clk`
  - `allwinner,sun9i-a80-apb1-clk`
- GT is registered as critical because the bus must remain enabled.

## Risks
- Factor math is handcrafted and clamps aggressively; edge rates may round more than callers expect.
- Every setup path ignores the return value of the factors registration helper, so registration failures only surface indirectly.
- APB1’s factor calculation uses derived `m`/`p` math that deserves hardware-spec verification because subtle off-by-one errors would distort bus timing.

## Test/build signals
- Built via OF init declarations, not probeable platform drivers.
- Runtime validation is successful provider creation and plausible recalc/set-rate behavior for each compatible.
- No selftests; the shared factors backend and SoC bus stability are the main signals.
