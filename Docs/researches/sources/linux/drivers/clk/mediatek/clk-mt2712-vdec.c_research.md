# Research: sources/linux/drivers/clk/mediatek/clk-mt2712-vdec.c

## Purpose
This file provides the MT2712 video decoder gate domain. It exposes one gate for the decoder core and two more for local arbiter and image-resizer support.

## Important APIs/Data Structures
Key structures are `vdec0_cg_regs`, `vdec1_cg_regs`, `vdec_clks[]`, and `vdec_desc`. All gates use `mtk_clk_gate_ops_setclr_inv`, so the domain follows inverted set/clear semantics.

## Control Flow
The OF match entry for `mediatek,mt2712-vdecsys` selects `vdec_desc`, and `mtk_clk_simple_probe()` handles registration and provider publication. Removal is routed to `mtk_clk_simple_remove()`.

## Dependencies
This file depends on the shared gate layer and on MT2712 top-tree parents, especially `vdec_sel`. Unlike some earlier MT2701 video drivers, all listed gates share the same named parent.

## Integration Points
It is a narrow domain that hands the selected `vdec_sel` source into internal VDEC gates used by decoder clients. The extra IMGRZ gate shows this block includes decode-adjacent preprocessing hardware, not just the core engine.

## Risks
With inverted semantics and multiple internal gates sharing a parent, partial failures may look like decoder functional bugs instead of clock-tree problems. There is also no local reset support here, so reset-related issues must be solved elsewhere.

## Test/Build Signals
Successful `mt2712-vdecsys` registration and clean consumer clock acquisition are the expected signals. If only decoder or image-resizer bring-up fails while top-level muxes look correct, this leaf domain becomes the next place to inspect.
