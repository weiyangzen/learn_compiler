# Research: sources/linux/drivers/clk/mediatek/clk-mt6795-vencsys.c

## Purpose
This file provides the MT6795 video encoder subsystem clock gates. It is a leaf provider for encoder, JPEG encode, JPEG decode, and larb-related clocks.

## Important APIs and data structures
- `struct mtk_gate_regs venc_cg_regs` describes the register block used by all VENC gates.
- `struct mtk_gate venc_clks[]` enumerates `venc_larb`, `venc_venc`, `venc_jpgenc`, and `venc_jpgdec`.
- `struct mtk_clk_desc venc_desc` is the descriptor consumed by the generic simple-probe helper.
- The compatible string is `mediatek,mt6795-vencsys`.

## Control flow
The file delegates probe/remove entirely to `mtk_clk_simple_probe()` and `mtk_clk_simple_remove()`. The common helper reads the descriptor from OF match data, registers the gates, and exposes the provider.

## Dependencies
Dependencies are the common MediaTek gate framework, Linux platform-driver support, and the MT6795 clock binding header. All gates depend on the top-level parent name `venc_sel`.

## Integration points
The exported clocks are consumed by MT6795 video encode and JPEG blocks. This driver integrates with the main MT6795 top clock provider by referencing the `venc_sel` parent clock name.

## Risks
The file is straightforward, but the module description text still says "vdecsys", which is a documentation inconsistency that can confuse maintenance. Because every gate shares the same parent, a parent-resolution failure can disable the whole encoder domain at once.

## Test and build signals
Expected signals are successful simple-probe registration and downstream encoder/JPEG drivers resolving the four gate names. Runtime encode and JPEG paths are the meaningful functional checks.
