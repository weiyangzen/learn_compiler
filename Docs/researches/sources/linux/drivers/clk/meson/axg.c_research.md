# Research: sources/linux/drivers/clk/meson/axg.c

## Purpose
This file declares the main AXG clock controller. It exports the primary PLLs, MPLLs, fclk divisions, PCIe clocks, clock81, peripheral gates, SD/eMMC clocks, display/video clocks, and other core AXG clock branches through a large indexed clock table.

## Important APIs/data structures
- Most clocks are `struct clk_regmap` instances carrying Meson-specific PLL, MPLL, mux, divider, gate, or VCLK-related data.
- Parent tables and fixed-factor helpers describe reusable sources such as the `fclk_div*` family and video clock divisors.
- `AXG_PCLK()` expands to large sets of peripheral bus gates, many marked `CLK_IGNORE_UNUSED`.
- `axg_hw_clks[]` is the full exported clock table, and `axg_clkc_data` wraps it for the generic syscon-backed Meson probe helper.

## Control flow
- The file is declarative: there is no custom probe logic beyond wiring `meson_clkc_syscon_probe()` into a standard OF platform driver for `"amlogic,axg-clkc"`.
- Clock subgraphs include raw/read-only PLLs, programmable MPLLs, a clock81 selector/divider/gate chain, SD/eMMC branch selectors, VPU/VAPB dual-path selection, and a large VCLK sub-tree with enable and fixed-factor stages.
- Runtime registration order and provider setup are handled by the generic Meson clock-controller utility code using the declared hardware-clock array.

## Dependencies
- Meson regmap, PLL, MPLL, and generic clock-controller utility helpers, plus AXG DT clock bindings.

## Integration points
- Provides the central AXG clock provider used by many SoC subsystems.
- Exports parent clocks used by the AO and audio clock controllers and by ordinary AXG peripheral drivers.
- Uses the syscon-based generic probe path, which implies the register block is obtained through a shared system controller mapping rather than a standalone MMIO resource.

## Risks
- The table is large and heterogenous, so parent/bitfield mistakes can have wide blast radius across unrelated subsystems.
- Many peripheral gates are still marked `CLK_IGNORE_UNUSED`, suggesting unresolved uncertainty about safe gating and firmware handoff.
- Several clocks are effectively firmware-owned or read-only, so Linux must coexist with bootloader programming rather than fully reconstruct the tree.

## Test/build signals
- Registered through `module_platform_driver()` with one OF compatible and Meson shared namespace import.
- The absence of file-local probe logic means successful generic registration is the main runtime signal.
- No direct tests are present; practical validation comes from broad AXG subsystem bring-up and rate/gate behavior across consumers.
