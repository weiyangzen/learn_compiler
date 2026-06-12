# Research: sources/linux/drivers/clk/mediatek/clk-mt6779-img.c

## Purpose
This file provides the MT6779 image subsystem clock domain. It exposes gates for two LARB paths and three major image engines: DIP, MFB, and WPE_A.

## Important APIs/Data Structures
The file is built around `img_cg_regs`, `img_clks[]`, and `img_desc`. All gates use `mtk_clk_gate_ops_setclr`, with `img_sel` as the common parent.

## Control Flow
The driver uses `mtk_clk_simple_probe()` selected by the `mediatek,mt6779-imgsys` OF match entry. Remove is handled by `mtk_clk_simple_remove()`.

## Dependencies
It depends on the shared MediaTek gate layer, MT6779 image dt-bindings, and the `img_sel` top-level mux defined elsewhere in the MT6779 clock tree.

## Integration Points
This is a narrow leaf domain that feeds MT6779 image-processing consumers. It is downstream of the top-level image selector but upstream of concrete DIP/MFB/WPE clients.

## Risks
The domain is small, so a single metadata bug has high impact. Since every gate shares the same parent, it can be difficult to distinguish an upstream `img_sel` issue from a local gate issue without register-level inspection.

## Test/Build Signals
The basic signals are successful provider registration and correct client acquisition of the listed image-engine gates. Image-only bring-up failures naturally narrow the search to this file and the shared `img_sel` parent path.
