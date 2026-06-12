# Research: sources/linux/drivers/clk/eswin/clk-eic7700.c

## Purpose
This file is the SoC-specific clock provider for the ESWIN EIC7700. It describes a large CRG register map, enumerates the clock tree as fixed-rate, PLL, fixed-factor, divider, mux, and gate clocks, and registers a onecell OF provider for the entire SoC.

## Important APIs/Data Structures
- Large static tables `eic7700_fixed_rate_clks`, `eic7700_pll_clks`, `eic7700_factor_clks`, `eic7700_div_clks`, `eic7700_gate_clks`, `eic7700_early_clks`, `eic7700_mux_clks`, and `eic7700_clks` encode the topology.
- Parent arrays built from `struct clk_parent_data` wire clock nodes to fixed-rate outputs or previously registered clocks.
- `eic7700_clk_pll_cpu_notifier_cb()` is a critical notifier guarding CPU PLL rate changes.
- `eic7700_clk_probe()` is the main registration pipeline.

## Control Flow
- Probe allocates `struct eswin_clock_data`, maps the CRG MMIO region, and registers clock classes in dependency order: fixed-rate, PLL, CPU PLL notifier, fixed-factor, standalone dividers/gates, early derived clocks, muxes, then the bulk `eic7700_clks` table.
- The CPU PLL notifier temporarily switches `mux_cpu_root_3mux1_gfree` to a low-power fallback parent before `clk_pll_cpu` rate changes and restores the original parent afterward.
- Final registration exports the full onecell clock provider through `devm_of_clk_add_hw_provider()`.

## Dependencies
- Depends on the reusable ESWIN helper layer in `clk.c` and descriptor macros/types from `common.h`.
- Uses device-tree clock IDs from `dt-bindings/clock/eswin,eic7700-clock.h`, platform-driver APIs, and notifier support from the common clock framework.

## Integration Points
- The file is the authoritative topology source for all EIC7700 clock consumers referenced by DT clock IDs.
- Parent ordering is encoded directly in the registration sequence; later tables rely on earlier IDs already being registered into `clk_data->hws`.
- The notifier path couples CPU-cluster mux behavior to the generic PLL helper implementation.

## Risks
- The topology is table-heavy and order-dependent; a misplaced ID or registration reorder can create null parent references or wrong rate propagation.
- Some gates are marked `CLK_IGNORE_UNUSED`, reflecting boot-critical expectations that are easy to regress.
- The CPU PLL notifier assumes a specific mux at `eic7700_mux_clks[0]` and low-power fallback at `eic7700_early_clks[11]`, so table reordering is risky.

## Test/Build Signals
- Build coverage is strong because the file exercises nearly every helper path in `clk.c`.
- Runtime signals include successful OF provider registration, absence of probe-time `dev_err_probe()` failures, and stable CPU rate switching under the notifier.
- The module metadata and `module_platform_driver()` entry make it straightforward to confirm binding against `eswin,eic7700-clock`.
