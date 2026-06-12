# Research: sources/linux/drivers/clk/mediatek/clk-mt6735-vencsys.c

## Purpose
This file implements the MT6735 video encoder clock domain. It exports gates for the encoder’s SMI LARB3 path, the VENC core, and JPEG encode/decode-related subpaths.

## Important APIs/Data Structures
The important data structures are `venc_cg_regs`, `vencsys_gates[]`, and `vencsys_clks`. Every gate uses `mtk_clk_gate_ops_setclr_inv`, and all listed clocks use `mm_sel` as their upstream parent.

## Control Flow
The `mediatek,mt6735-vencsys` OF match selects `vencsys_clks`, and `mtk_clk_simple_probe()` performs registration and provider publication. Removal is routed through the shared simple-remove helper.

## Dependencies
It depends on shared gate infrastructure, MT6735 VENC dt-bindings, and the top-level MT6735 `mm_sel` clock.

## Integration Points
This is a narrow leaf under the multimedia clock tree that serves VENC and JPEG consumers. The file’s reuse of `mm_sel` for all gates means rate selection stays centralized in topckgen while this driver only controls local enables.

## Risks
Because all gates share the same parent, local metadata bugs are more likely than upstream topology differences. Inverted gate semantics remain the main source of bring-up confusion.

## Test/Build Signals
Signals include successful provider registration and correct consumer acquisition for VENC/JPEG blocks. If the whole domain fails uniformly, the shared `mm_sel` parent or gate polarity is the most likely issue.
