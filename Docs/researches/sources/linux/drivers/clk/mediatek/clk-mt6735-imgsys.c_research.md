# Research: sources/linux/drivers/clk/mediatek/clk-mt6735-imgsys.c

## Purpose
This file provides the MT6735 image subsystem clock domain. It exposes gates for the SMI larb, camera front-end paths, sensor timing, SUFOD, and face-detection hardware.

## Important APIs/Data Structures
The subsystem is encoded by `imgsys_cg_regs`, `imgsys_gates[]`, and `imgsys_clks`. All gates use standard `mtk_clk_gate_ops_setclr`, and the descriptor is selected via the `mediatek,mt6735-imgsys` OF match entry.

## Control Flow
The driver has no custom probe logic. `mtk_clk_simple_probe()` consumes `imgsys_clks`, registers the listed gates as a onecell provider, and `mtk_clk_simple_remove()` tears them down.

## Dependencies
It depends on shared gate support, MT6735 image dt-bindings, and the `mm_sel` parent exported by the MT6735 topckgen driver.

## Integration Points
This is a straightforward leaf under the MT6735 multimedia clock tree. Camera and image-processing consumers use it to obtain domain-local enables after top-level muxes have selected the upstream rate source.

## Risks
The file is simple enough that almost all real risk lives in static gate metadata. A wrong bit position or parent name would not be caught locally and would instead surface as imaging bring-up failures.

## Test/Build Signals
Signals are successful provider registration and clean downstream clock lookup by image/camera clients. Since every gate shares the same top-level parent style, failures here tend to be easy to isolate to this leaf or to `mm_sel`.
