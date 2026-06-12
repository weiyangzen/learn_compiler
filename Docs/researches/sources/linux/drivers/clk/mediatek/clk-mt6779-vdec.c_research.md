# Research: sources/linux/drivers/clk/mediatek/clk-mt6779-vdec.c

## Purpose
This file provides the MT6779 video decoder gate domain. It exposes one gate for the decoder core and one for the associated LARB1 path.

## Important APIs/Data Structures
The main local structures are `vdec0_cg_regs`, `vdec1_cg_regs`, `vdec_clks[]`, and `vdec_desc`. Both gates use `mtk_clk_gate_ops_setclr_inv`.

## Control Flow
The driver matches `mediatek,mt6779-vdecsys` and delegates all registration/removal work to `mtk_clk_simple_probe()` and `mtk_clk_simple_remove()`. The domain is fully described by static tables.

## Dependencies
It depends on shared gate infrastructure, MT6779 VDEC dt-bindings, and the `vdec_sel` parent from the top-level MT6779 clock tree.

## Integration Points
This leaf domain is the handoff between the selected VDEC source and local decoder/LARB enables used by video-decoder consumers.

## Risks
A two-gate domain gives little redundancy, and inverted gate semantics remain easy to misread during debug. Since both gates share the same parent name, upstream and local failures can look very similar.

## Test/Build Signals
Signals include successful provider registration and working decoder-client acquisition of both the core and larb gates. If only memory access fails while the core looks active, the separate LARB gate is the first place to inspect.
