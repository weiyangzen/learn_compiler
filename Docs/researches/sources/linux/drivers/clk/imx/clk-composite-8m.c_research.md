# Research: sources/linux/drivers/clk/imx/clk-composite-8m.c

## Purpose
Implements i.MX8M composite clocks with custom divider, mux, and gate behavior matching the CCM slice layout, including a two-stage predivider/postdivider calculation for bus composites.

## Important APIs/Data Structures
Custom ops include `imx8m_clk_composite_divider_ops`, `imx8m_clk_composite_mux_ops`, and `imx8m_clk_composite_gate_ops`. The constructor `__imx8m_clk_hw_composite()` allocates generic `clk_mux`, `clk_divider`, and optional `clk_gate` pieces and selects behavior using `composite_flags` like `IMX_COMPOSITE_CORE` and `IMX_COMPOSITE_BUS`.

## Control Flow
The divider recalc path reads both prediv and div fields, while set-rate searches all legal divider pairs to minimize error. Mux set-parent writes the same selection twice to keep duplicated selector interfaces aligned, and gate enable sets the gate bit while disable is intentionally a no-op hook because the composite framework expects one.

## Dependencies
Depends on Linux common clock ops, MMIO, `imx_ccm_lock`, and constants/macros from the i.MX shared `clk.h` header.

## Integration Points
Used by i.MX8M SoC drivers to create composite slices instead of hand-assembling mux/divider/gate pieces. The generic return type `struct clk_hw *` lets it fit into onecell arrays and larger derived trees.

## Risks
The brute-force divider search is simple but assumes legal hardware divisors map linearly from 1 upward. The custom gate disable hook intentionally does nothing, so callers must understand that disabling may not actually clear hardware state unless another layer handles it.

## Test/Build Signals
Runtime validation is successful parent switching, rate programming, and stable clocks on i.MX8M slices, especially for bus composites that use the paired prediv/postdiv logic. Build coverage comes from SoC drivers linking against this helper.
