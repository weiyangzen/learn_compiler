# Research: sources/linux/drivers/clk/mediatek/clk-mt2712-venc.c

## Purpose
This file implements the MT2712 video encoder gate domain. It publishes gates for the VENC core, a local SMI/common path, and an SMI LARB6 path.

## Important APIs/Data Structures
The local clock description consists of `venc_cg_regs`, `venc_clks[]`, and `venc_desc`. All gates use `mtk_clk_gate_ops_setclr_inv`; parents are split between `mm_sel`, `venc_sel`, and `jpgdec_sel`.

## Control Flow
Like most MT2712 leaf drivers, it relies on `mtk_clk_simple_probe()` selected via the `mediatek,mt2712-vencsys` OF match table. The common helper registers the onecell provider and cleans it up on remove.

## Dependencies
The driver depends on the shared gate helper plus upstream parents from the MT2712 main clock tree. The `jpgdec_sel` parent on the SMI LARB6 gate is an interesting cross-domain link that couples encoder-side memory access to the JPEG-decoder top mux source.

## Integration Points
It is the gate-layer handoff between the MT2712 top clock tree and VENC clients. The mixed parent set means encoder performance and memory-path behavior may depend on more than one upstream top mux.

## Risks
That mixed parent set is the main local complexity: one domain combines `mm_sel`, `venc_sel`, and `jpgdec_sel`, so parent naming mistakes can affect only part of the encoder path. Inverted gate semantics remain a secondary debugging risk.

## Test/Build Signals
The build/runtime signal is successful provider registration and correct enable behavior for VENC clients. If only the memory-side LARB path fails while the core gate works, the unusual `jpgdec_sel` parent is a likely point of investigation.
