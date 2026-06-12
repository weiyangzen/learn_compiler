# Research: sources/linux/drivers/clk/mediatek/clk-mt6765-img.c

## Purpose
This file implements the MT6765 image-processing clock domain. It exposes gates for LARB2, DIP, FDVT, DPE, and RSC blocks used by the image subsystem.

## Important APIs/Data Structures
The local description is `img_cg_regs`, `img_clks[]`, and `img_desc`. All gates use standard set/clear semantics through `mtk_clk_gate_ops_setclr`.

## Control Flow
Probe is entirely descriptor-driven through `mtk_clk_simple_probe()` and the `mediatek,mt6765-imgsys` match entry. Removal uses the paired common helper.

## Dependencies
It depends on the MediaTek gate helper layer, MT6765 image dt-bindings, and the `mm_ck` parent exported by `clk-mt6765.c`.

## Integration Points
This is the image-processing leaf beneath the MT6765 main multimedia clock tree. Downstream image/IP block drivers use this provider to acquire and gate their local clocks.

## Risks
The file is small and low-logic, so most risk is in static gate metadata. Since every gate uses the same parent domain, total image bring-up failures may trace to the upstream multimedia path rather than this file itself.

## Test/Build Signals
The main signals are successful onecell provider registration and correct image-client clock acquisition. Per-block failures would usually indicate wrong IDs or bit positions in the gate table.
