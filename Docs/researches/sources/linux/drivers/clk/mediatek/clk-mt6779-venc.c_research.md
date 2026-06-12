# Research: sources/linux/drivers/clk/mediatek/clk-mt6779-venc.c

## Purpose
This file implements the MT6779 video encoder gate domain. It exports gates for the local LARB path, VENC core, JPEG encoder, and a GALS connection.

## Important APIs/Data Structures
The key data structures are `venc_cg_regs`, `venc_clks[]`, and `venc_desc`. Every gate uses `mtk_clk_gate_ops_setclr_inv` and shares `venc_sel` as the parent.

## Control Flow
Probe is descriptor-driven through `mtk_clk_simple_probe()` and the `mediatek,mt6779-vencsys` match entry. Removal is delegated to `mtk_clk_simple_remove()`.

## Dependencies
The driver depends on the shared gate helper layer, MT6779 VENC dt-bindings, and the top-level `venc_sel` source defined elsewhere in the MT6779 clock tree.

## Integration Points
This is the final local enable layer for encoder-side clients on MT6779. By keeping all gates under one parent, the file assumes rate selection is already solved upstream and only local domain gating remains.

## Risks
The narrow domain means a single metadata or polarity issue disables all encoder-side blocks. The presence of a GALS gate also means integration problems can appear as inter-domain connectivity failures rather than pure encoder-core failures.

## Test/Build Signals
Expected signals are successful provider registration and clean acquisition by encoder/JPEG clients. If all VENC consumers fail together, this file or the shared `venc_sel` parent path is the natural focus.
