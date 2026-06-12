# Research: sources/linux/drivers/clk/mediatek/clk-mt2701-eth.c

## Purpose
This file implements the MT2701 Ethernet subsystem clock provider. It exposes gates for HSDMA, Ethernet switch logic, GP clocks, PCM, GDMA, I2S, and crypto engines, and it also advertises a simple reset controller for the ETHSYS block.

## Important APIs/Data Structures
Key structures are `eth_cg_regs`, `eth_clks[]`, `clk_rst_desc`, and `eth_desc`. The gate table uses `mtk_clk_gate_ops_no_setclr_inv`, reflecting a status-only register layout with inverted semantics.

## Control Flow
The driver is table-driven and uses `mtk_clk_simple_probe()` for registration against the `mediatek,mt2701-ethsys` compatible. During probe the common helper registers both the gates and the reset description from `eth_desc`; remove tears them down through the paired common helper.

## Dependencies
The file depends on the shared gate and clock-description helpers, MT2701 clock IDs, and parent clocks such as `ethif_sel`, `ethpll_500m_ck`, and `trgpll` coming from the MT2701 main clock tree.

## Integration Points
ETHSYS is tightly coupled to the main MT2701 PLL/factor hierarchy because several gates directly name PLL-derived parents. The reset description also makes this node an integration point for Ethernet-related device resets, not only clocks.

## Risks
Using a status-only register with inverted semantics is easy to misread during bring-up. Because the reset controller exposes only bank offsets and not a richer index map, downstream users must already agree on reset numbering from DT bindings.

## Test/Build Signals
Expected signals are successful registration of both clock and reset functionality under `mt2701-ethsys`. Runtime validation comes from Ethernet consumers being able to acquire gates and perform reset operations without polarity mismatches.
