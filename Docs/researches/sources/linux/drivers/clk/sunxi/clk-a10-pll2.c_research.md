# Research: sources/linux/drivers/clk/sunxi/clk-a10-pll2.c

## Purpose
This file implements the legacy PLL2 clock provider for A10/A13-style hardware, exporting four related outputs from one register block: 1x, 2x, 4x, and 8x.

## Important APIs/Data Structures
- Register field constants describe the pre-divider, multiplier, post-divider, gate bit, and number of outputs.
- `sun4i_pll2_setup()` builds a divider clock for the prediv stage, a composite base clock for the gated multiplier stage, and fixed-factor child outputs.
- `struct clk_onecell_data` plus the `clks[]` array provide the onecell provider interface.
- `SUN4I_A10_PLL2_*` IDs from the dt-binding header index the exported outputs.

## Control Flow
- Early OF setup maps the register, allocates onecell state, registers the pre-divider and composite base clock, programs the hardware post-divider field to a known value, then registers four fixed-factor clocks derived from the base.
- `post_div_offset` adjusts the programmed hardware value for the A10 versus A13 variant.
- The final step publishes the onecell provider with `of_clk_add_provider()`.

## Dependencies
- Linux clock-provider, MMIO, OF, OF-address, slab helpers, and `dt-bindings/clock/sun4i-a10-pll2.h`.

## Integration Points
- Bound by `allwinner,sun4i-a10-pll2-clk` and `allwinner,sun5i-a13-pll2-clk`.
- Acts as a multi-output legacy provider consumed by audio-related clients and downstream composite clocks.

## Risks
- The driver writes the post-divider field unconditionally during setup.
- The base clock names `"pll2-prediv"` and `"pll2-base"` are internal helper names, so naming collisions or assumptions outside this file would be fragile.
- The comments make clear that some outputs are modeled as fixed factors rather than by exposing the raw hardware post-divider behavior directly.

## Test/Build Signals
- Build signal is successful compilation and correct binding-ID use.
- Runtime signals are successful onecell provider registration and correct ratios among 1x/2x/4x/8x outputs.
