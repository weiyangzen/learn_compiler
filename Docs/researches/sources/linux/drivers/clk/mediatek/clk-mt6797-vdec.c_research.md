# Research: sources/linux/drivers/clk/mediatek/clk-mt6797-vdec.c

## Purpose
This file registers the MT6797 video decoder clock gates. It provides the engine, active, core, and LARB clocks for the decoder block.

## Important APIs and data structures
- `struct mtk_gate_regs vdec0_cg_regs` and `vdec1_cg_regs` describe two register banks.
- `struct mtk_gate vdec_clks[]` exports `vdec_cken_eng`, `vdec_active`, `vdec_cken`, and `vdec_larb1_cken`.
- `struct mtk_clk_desc vdec_desc` packages the gate table for generic probing.
- The node compatible is `mediatek,mt6797-vdecsys`.

## Control flow
The driver is fully descriptor-based. `mtk_clk_simple_probe()` uses the match data to register the gates and expose the provider, and `mtk_clk_simple_remove()` handles removal.

## Dependencies
Dependencies include the MediaTek common gate framework, Linux platform-driver support, and the MT6797 clock binding header. Upstream parent clocks `vdec_sel` and `mm_sel` must be available.

## Integration points
The decoder hardware and related memory clients consume these clocks. The separate LARB gate integrates VDEC with the broader MM/interconnect clocking model rather than keeping everything inside one local register bank.

## Risks
This file uses inverse set/clear gate operations split across two banks, so bank or shift mistakes would not fail uniformly. The `vdec_active` and `vdec_cken_eng` distinctions imply hardware-specific enable semantics; removing or renaming one can break decode even if a similarly named gate still exists.

## Test and build signals
Useful signals are successful simple-probe registration and downstream decoder drivers obtaining all four clocks. Decode initialization provides the strongest runtime validation.
