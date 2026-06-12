# Research: sources/linux/drivers/clk/mediatek/clk-mt7622.c

## Purpose
This file is the main MT7622 top/peripheral clock driver. It contains the large root mux tree, fixed factors, top/peripheral gates, adjustable dividers, and a peripheral reset descriptor used by the generic simple-probe path.

## Important APIs and data structures
- Parent-name arrays define the selectable sources for AXI, memory, flash, SPI, MSDC, audio, USB, and other domains.
- `struct mtk_gate_regs top0_cg_regs`, `top1_cg_regs`, `peri0_cg_regs`, and `peri1_cg_regs` describe the gate banks.
- `top_divs[]`, `top_fixed_clks[]`, `top_muxes[]`, and `top_adj_divs[]` model the root tree.
- `peri_clks[]` and `peri_muxes[]` cover the pericfg branch.
- `struct mtk_clk_rst_desc clk_rst_desc` provides a simple reset bank for pericfg.
- `struct mtk_clk_desc topck_desc` and `peri_desc` package the two subproviders.

## Control flow
The file does not implement a custom probe. A single platform driver uses `mtk_clk_simple_probe()` with OF match data that selects either the `mediatek,mt7622-topckgen` descriptor or the `mediatek,mt7622-pericfg` descriptor. The helper registers the clock objects listed in the chosen descriptor and publishes the provider. Removal is delegated to `mtk_clk_simple_remove()`.

## Dependencies
The driver depends on `clk-cpumux.h`, `clk-gate.h`, `clk-mtk.h`, the MT7622 clock binding header, Linux platform-driver support, and generic Linux `clk.h` consumer definitions. It assumes the shared MediaTek helper can register a descriptor containing fixed clocks, factors, composites, dividers, gates, and optional reset support.

## Integration points
This file is the main source of parent names for other MT7622 clock-domain drivers, including apmixed, infra, audio, Ethernet, and HIF. The `peri_desc` reset descriptor also integrates with reset consumers in the peripheral domain. Because the driver exports both top and pericfg providers, it is central to the MT7622 SoC clock topology.

## Risks
The file is broad and heterogeneous, mixing root clocks and peripheral details in one translation unit. Incorrect descriptor selection by compatible would produce a structurally valid but semantically wrong provider. Since both providers depend on many name-based parent references, refactors are prone to break downstream leaf drivers without causing compile failures.

## Test and build signals
Good signals include successful probe of both `mediatek,mt7622-topckgen` and `mediatek,mt7622-pericfg` nodes, correct registration of the pericfg reset controller, and successful downstream resolution of common parent names such as `axi_sel`, `uart_sel`, `spi0_sel`, and `aud1_sel`. Storage, USB, and network clients provide practical runtime coverage.
