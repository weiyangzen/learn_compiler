# Research: sources/linux/drivers/clk/meson/t7-pll.c

## Purpose
This file describes the T7 PLL providers: GP0, GP1, HIFI, PCIe, MPLL, HDMI, and MCLK PLL blocks. It exports the high-frequency roots and post-divided derivatives that feed the T7 peripheral controller and SoC multimedia domains.

## Important APIs/Data Structures
The implementation is composed from `struct clk_regmap` objects backed by `meson_clk_pll_data`, `meson_clk_mpll_data`, `clk_regmap_div_data`, `clk_regmap_gate_data`, `clk_regmap_mux_data`, and fixed-factor clocks. Important configuration tables include `pll_mult_range` constraints, the special `t7_pcie_pll_init_regs[]` register sequence, and `t7_mclk_div[]` for the MCLK pre-divider. Each PLL family has its own `clk_hw` array and `meson_clkc_data`, and all are selected through `t7_pll_clkc_match_table`.

## Control Flow
Probe enters through `meson_clkc_mmio_probe`, but the compatible string determines which subset of clocks is instantiated: GP0, GP1, HIFI, PCIe, MPLL, HDMI, or MCLK. Within each subset, the file defines layered trees such as DCO -> divider -> gate or DCO -> pre-divider -> mux -> gate. The PCIe PLL path is special because it relies on a strict init sequence and a custom `meson_clk_pcie_pll_ops` implementation to generate a precise PHY reference.

## Dependencies
The file depends on common clock framework headers plus Meson-specific helpers in `clk-regmap.h`, `clk-pll.h`, `clk-mpll.h`, and `meson-clkc-utils.h`. It also depends on the DT binding header `amlogic,t7-pll-clkc.h` to align exported IDs with consumers.

## Integration Points
The T7 peripheral controller and SoC DTS consume these clocks by name and by DT clock ID. Parent names such as `in0`, `in1`, and `in2` make board-level input clock wiring part of the contract. The provider is split across multiple compatibles, so DTS nodes must bind the correct register window and compatible pair for each PLL block.

## Risks
PLL init values are hardware-specific and not self-explanatory, which makes refactoring risky. The PCIe block is especially sensitive because its rate target is strict and its enable sequence includes ordered delays and register rewrites. Splitting the provider by compatible also means mismatched DT descriptions can register only part of the expected root clock set, leaving downstream controllers with unresolved parents.

## Test/Build Signals
Build-time signals are successful compilation of the Meson PLL helpers and DT binding references. Runtime validation should confirm that each compatible node probes, exported clocks appear in `clk_summary`, and rate-sensitive consumers such as PCIe PHYs, HDMI, and media/audio MCLK outputs receive plausible frequencies. Lock failures, wrong parent names, or missing nodes are likely to surface quickly during subsystem initialization.
