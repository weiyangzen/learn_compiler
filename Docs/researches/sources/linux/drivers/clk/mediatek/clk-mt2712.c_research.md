# Research: sources/linux/drivers/clk/mediatek/clk-mt2712.c

## Purpose
This is the main MT2712 clock topology driver. It defines the fixed clocks, factor clocks, top-level muxes, MCU muxes, audio dividers, top/infra/peri gate domains, and reset-controller descriptions that form the root clock tree for the SoC outside the dedicated APMIXEDSYS PLL driver.

## Important APIs/Data Structures
Major structures include `top_fixed_clks`, `top_divs`, `top_muxes`, `mcu_muxes`, `top_adj_divs`, `top_clks`, `infra_clks`, `peri_clks`, `clk_rst_desc`, and the descriptor objects `topck_desc`, `mcu_desc`, `infra_desc`, and `peri_desc`. The driver itself uses a simple `of_match` table with `mtk_clk_simple_probe()`.

## Control Flow
Probe is entirely descriptor-driven: the OF compatible selects one descriptor, and the common simple-probe helper registers the corresponding fixed clocks, factors, composites, dividers, gates, and optional resets. The file’s real complexity lies in the large static parent arrays and mux tables that encode the top-level routing policy for buses, multimedia, storage, audio, Ethernet, and CPU clusters.

## Dependencies
It depends on shared MediaTek clock helpers from `clk-mtk.h` and `clk-gate.h`, MT2712 dt-binding IDs, and the PLL outputs provided by `clk-mt2712-apmixedsys.c`. The reset descriptors rely on the generic MediaTek reset framework.

## Integration Points
This file is the center of the MT2712 non-PLL clock tree. All listed MT2712 subsystem drivers consume parents defined here, and the `mcu_desc` clocks directly affect CPU-cluster source selection.

## Risks
The file encodes a very large parent graph, so naming drift or bitfield mistakes can have wide downstream effects while remaining syntactically valid. Its descriptor-driven simplicity also means correctness lives almost entirely in static metadata rather than executable logic, which makes review discipline critical.

## Test/Build Signals
The strongest signals are successful provider publication for `mediatek,mt2712-topckgen`, `-mcucfg`, `-infracfg`, and `-pericfg`, plus stable downstream probing of MT2712 multimedia, storage, and CPU-related consumers. Widespread parent-resolution failures usually implicate this file or the companion APMIXEDSYS PLL provider.
