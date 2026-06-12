# Research: sources/linux/drivers/clk/sunxi/clk-sunxi.c

## Purpose
Acts as a shared clock-definition hub for older Sunxi SoCs. It implements factor calculators and registration helpers for multiple PLLs, muxes, dividers, and derived leaf-divider clock families, then binds them to DT compatibles through `CLK_OF_DECLARE`.

## Important APIs/data structures
- Factor getters for many clock types, including:
  - `sun4i_get_pll1_factors()`
  - `sun6i_a31_get_pll1_factors()`
  - `sun8i_a23_get_pll1_factors()`
  - `sun4i_get_pll5_factors()`
  - `sun6i_a31_get_pll6_factors()`
  - `sun5i_a13_get_ahb_factors()`
  - `sun6i_get_ahb1_factors()`
  - `sun4i_get_apb1_factors()`
  - `sun7i_a20_get_out_factors()`
- Registration helpers:
  - `sunxi_factors_clk_setup()`
  - `sunxi_mux_clk_setup()`
  - `sunxi_divider_clk_setup()`
  - `sunxi_divs_clk_setup()`
- Shared metadata structures: `clk_factors_config`, `factors_data`, `mux_data`, `div_data`, and `divs_data`.

## Control flow
The file is almost entirely declarative boot-time setup. Each compatible string points to a tiny wrapper that calls one of the generic setup helpers with SoC-specific metadata. The helpers map MMIO, read parent names and output names from DT, construct the appropriate CCF object type, and register it as an OF provider. `sunxi_divs_clk_setup()` is the most complex path: it first registers a base factor clock, then creates one or more leaf outputs as fixed factors, configurable dividers, optional gates, or a direct alias to the base factor clock, packaging each nontrivial leaf as a composite clock.

## Dependencies
- Heavy use of CCF helpers for muxes, dividers, fixed factors, gates, and composite clocks.
- OF-only initialization and provider registration.
- The shared Sunxi factors backend via `clk-factors.h`.

## Integration points
- This file is effectively the DT compatibility map for many Sun4i/Sun5i/Sun6i/Sun7i/Sun8i clock node types.
- Exposes both simple single-clock providers and sparse onecell providers.
- Some clocks are marked critical to prevent accidental disable, notably CPU/DDR-like paths.

## Risks
- Large surface area and hand-coded arithmetic make this file sensitive to hardware-spec mistakes.
- Several helpers have manual cleanup paths and partial error handling; registration failures can leak state or leave mapped regions around.
- Parent-order assumptions and output-name conventions are embedded in the logic, especially in `sunxi_divs_clk_setup()`.

## Test/build signals
- Built through many `CLK_OF_DECLARE` hooks rather than normal probe entry points.
- No local tests; validation comes from successful boot-time clock registration and stable downstream subsystems.
- The breadth of compatibles makes DT coverage and clock-tree inspection the key verification methods.
