# Research: sources/linux/drivers/clk/mediatek/clk-mt2701-vdec.c

## Purpose
This file implements the MT2701 video decoder clock domain. It exposes one gate for the decoder core clock generator and one for the associated local arbiter path.

## Important APIs/Data Structures
The core definitions are `vdec0_cg_regs`, `vdec1_cg_regs`, `vdec_clks[]`, and `vdec_desc`. Both gates use `mtk_clk_gate_ops_setclr_inv`, so gate polarity is inverted relative to standard setclr behavior.

## Control Flow
The driver is declarative. `mtk_clk_simple_probe()` registers the two gates and their onecell provider when the `mediatek,mt2701-vdecsys` node appears; `mtk_clk_simple_remove()` handles teardown.

## Dependencies
It depends on the shared gate helper layer, MT2701 clock IDs, and parent clocks exported by the main MT2701 clock tree, notably `vdec_sel` and `mm_sel`.

## Integration Points
This domain is a narrow but important handoff from the top multimedia muxes to video decoder consumers. A decoder block using both core and arbiter clocks will depend on this provider being present before its own probe completes.

## Risks
The different parents for the two gates mean a partially working decoder can occur if only one upstream path is wrong. Inverted semantics also increase the chance of confusion when inspecting status registers during debug.

## Test/Build Signals
Expected signals are a clean onecell provider registration and successful decoder consumer binding. Runtime enable mismatches would likely show up as decode engine timeouts or interconnect access failures.
