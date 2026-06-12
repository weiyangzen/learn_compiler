# Research: sources/linux/drivers/clk/ti/gate.c

## Purpose
This file implements TI gate-clock registration paths for standalone and composite clocks, including special variants for clockdomain-managed gates, wait-capable gates, OMAP3 erratum i556 HSDIV restore behavior, and platform-specific wait semantics.

## Important APIs/data structures
- `omap_gate_clkdm_clk_ops`, `omap_gate_clk_ops`, `omap_gate_clk_hsdiv_restore_ops`: primary `clk_ops` variants.
- `omap36xx_gate_clk_enable_with_hsdiv_restore()`: special enable path that rewrites a parent divider to restore HSDIV state after PWRDN.
- `_register_gate()` and `_of_ti_gate_clk_setup()`: core standalone gate registration helpers.
- `_of_ti_composite_gate_clk_setup()`: component registration path for composite gates.
- Multiple `CLK_OF_DECLARE` entry points such as `"ti,gate-clock"`, `"ti,wait-gate-clock"`, `"ti,hsdiv-gate-clock"`, and composite variants.

## Control flow
Standalone registration uses `_of_ti_gate_clk_setup()`: resolve register/bit, parse properties like `ti,set-rate-parent` and `ti,set-bit-to-disable`, allocate `clk_hw_omap`, register it, and publish an OF provider.

Composite registration is lighter: `_of_ti_composite_gate_clk_setup()` allocates a `clk_hw_omap`, resolves register/bit, attaches the selected `clk_hw_omap_ops`, and hands the object to `ti_clk_add_component()`.

The erratum-specific enable path first uses the default gate enable, then walks up two parent levels to find the HSDIV divider and performs a dummy write followed by the original value to refresh the divider state.

## Dependencies
- Default gate behavior from `clkt_dflt.c`.
- Clockdomain control from `clockdomain.c`.
- Interface wait ops from `clkt_iclk.c`.
- Composite assembly from `composite.c`.

## Integration points
- DT nodes with various TI gate-compatible strings are routed here.
- `clkctrl.c` can also reuse `omap_gate_clk_ops` for synthesized clkctrl sub-gates.
- OMAP36xx HSDIV-related outputs depend on the special restore path.

## Risks
- The erratum workaround assumes a specific parent topology (`gate -> x2 -> divider`); topology drift would mis-handle the restore write.
- Standalone registration skips register resolution for `clkdm` gate ops, which means those clocks are about clockdomain usecounting rather than MMIO gating.
- Wrong use of `ti,set-bit-to-disable` in DT inverts semantics silently.

## Test/build signals
- Build signal: many `CLK_OF_DECLARE` entry points show broad DT surface area.
- Runtime signal: OMAP36xx erratum cases should avoid divider-reset regressions after re-enable.
- Runtime signal: composite gate nodes should not publish providers directly; they should only become usable once `composite.c` assembles them.
