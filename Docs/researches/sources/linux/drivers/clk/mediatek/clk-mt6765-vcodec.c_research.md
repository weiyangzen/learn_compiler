# Research: sources/linux/drivers/clk/mediatek/clk-mt6765-vcodec.c

## Purpose
This file provides the MT6765 video codec gate domain. It exposes gates for the local LARB path, VENC core, JPEG encode path, and a VDEC-related local path within the VCODECSYS block.

## Important APIs/Data Structures
The subsystem is described by `venc_cg_regs`, `venc_clks[]`, and `venc_desc`. All gates use inverted set/clear semantics through `mtk_clk_gate_ops_setclr_inv`.

## Control Flow
The driver matches `mediatek,mt6765-vcodecsys` and delegates registration to `mtk_clk_simple_probe()`. The common helper handles provider publication and removal.

## Dependencies
It depends on shared gate helpers, MT6765 vcodec dt-bindings, and `mm_ck` from the main MT6765 clock tree as the parent for all listed gates.

## Integration Points
This is the codec-domain handoff from top-level multimedia selection to local encoder/decoder-related blocks. It is likely consumed by both video codec and JPEG hardware drivers.

## Risks
The all-`mm_ck` parent model simplifies topology but means an upstream multimedia issue can look identical to a local gate issue. Inverted semantics remain the main local debugging hazard.

## Test/Build Signals
Expected signals are successful provider registration and working codec-client acquisition of LARB/VENC/JPGENC/VDEC-adjacent gates. Failures clustered around codec bring-up would point here or to the MT6765 main multimedia parent path.
