# Research: sources/linux/drivers/clk/mediatek/clk-mt2712-jpgdec.c

## Purpose
This file implements the MT2712 JPEG decoder clock provider. It exposes two gates for JPEG decode engine paths inside the dedicated JPGDECSYS block.

## Important APIs/Data Structures
The subsystem is described by `jpgdec_cg_regs`, `jpgdec_clks[]`, and `jpgdec_desc`. Both gates use `mtk_clk_gate_ops_setclr_inv`, so logical enable follows inverted set/clear semantics.

## Control Flow
Probe is delegated to `mtk_clk_simple_probe()` through the `mediatek,mt2712-jpgdecsys` OF match. The common helper registers the two gates as a onecell provider and removes them again through `mtk_clk_simple_remove()`.

## Dependencies
The file depends on shared gate infrastructure, MT2712 dt-binding IDs, and the `jpgdec_sel` parent clock exported by the MT2712 top tree.

## Integration Points
This is a small leaf domain that bridges a single top-level JPEG decoder source into dedicated hardware gates. Consumers in the JPEG decode pipeline depend on this provider rather than using the top mux directly.

## Risks
Because the domain is tiny, a single metadata error disables the entire JPEG decode block. Inverted gate semantics are again the main local source of confusion.

## Test/Build Signals
Signals are straightforward: successful provider registration for `mt2712-jpgdecsys` and working downstream acquisition by JPEG decode clients. If the parent `jpgdec_sel` is unresolved, failures will surface immediately.
