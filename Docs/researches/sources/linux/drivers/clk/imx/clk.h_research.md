# Research: sources/linux/drivers/clk/imx/clk.h

## Purpose
This header is the main internal construction kit for i.MX clock drivers. It centralizes enum and rate-table types for multiple PLL families, declares all shared helper constructors, and wraps the common clock framework with a large macro layer that standardizes locking, parent flags, and registration conventions across i.MX SoC clock-controller files.

## Important APIs and data structures
- Exported globals: `imx_ccm_lock` and `mcore_booted`.
- PLL description types: `enum imx_pllv1_type`, `enum imx_pllv3_type`, `enum imx_pllv4_type`, `enum imx_pll14xx_type`, `enum imx_pfdv2_type`, plus `struct imx_pll14xx_rate_table`, `struct imx_pll14xx_clk`, `struct imx_fracn_gppll_rate_table`, and `struct imx_fracn_gppll_clk`.
- Helper declarations cover fixed clocks, muxes, dividers, gate variants, PFDs, busy mux/dividers, composite clocks, CPU clocks, firmware-managed clocks, and SoC-specific composite wrappers like `imx93_clk_composite_flags()`.
- Macro wrappers such as `imx_clk_gate2()`, `imx_clk_hw_mux_flags()`, and `imx8m_clk_hw_composite_*()` encode recurring flag combinations and lock usage.

## Control flow
- The header itself has no runtime logic, but it shapes control flow in every i.MX clock driver by funneling registrations through a stable set of helper constructors.
- Inline helpers ensure divider, gate, and mux registrations consistently use `imx_ccm_lock`.
- Composite macros choose different composite personalities, including bus/core classifications and firmware-managed no-cache variants.

## Dependencies
- Linux common clock framework headers and bit helpers.
- Implementations scattered across the i.MX clock directory, not in this header.
- Device-tree consumers through helpers such as `imx_obtain_fixed_of_clock()` and `imx_get_clk_hw_by_name()`.

## Integration points
- Included by nearly every i.MX clock implementation file.
- Encodes how SoC-specific drivers express clocks in terms of common framework primitives.
- Bridges older `struct clk *` style helpers and newer `struct clk_hw *` helpers via the `to_clk()` wrapper.

## Risks
- The macro-heavy API makes call sites concise but hides flag choices and parent-propagation behavior, which can complicate debugging.
- Header changes have broad blast radius because almost every i.MX driver includes it.
- Several helper families exist in both `clk` and `clk_hw` forms, so mismatched expectations about ownership or error handling can create subtle bugs.

## Test/build signals
- Build signal is successful compilation of the entire i.MX clock subtree against these declarations and macros.
- Runtime signal is indirect: stable lock usage, consistent clock registration flags, and correct composite behavior across supported i.MX SoCs.
- No direct tests live in the header; regressions usually appear as widespread compile errors or SoC-specific clock-tree misbehavior.
