# Research: sources/linux/drivers/clk/mediatek/clk-mt2712-img.c

## Purpose
This driver provides the MT2712 IMGSYS gate domain. It exposes clocks for image SMI access, SCAM sensor infrastructure, and multiple camera SV paths.

## Important APIs/Data Structures
The key pieces are `img_cg_regs`, `img_clks[]`, and `img_desc`. The gate table uses `mtk_clk_gate_ops_no_setclr`, and parent names include both the generic multimedia parent `mm_sel` and the fixed `csi0` source.

## Control Flow
The file is a standard descriptor-based leaf driver: OF match data for `mediatek,mt2712-imgsys` points to `img_desc`, `mtk_clk_simple_probe()` registers all gates, and the common remove helper undoes the setup.

## Dependencies
It depends on the shared gate framework, MT2712 image dt-bindings, and on upstream parents from the MT2712 top clock driver. The unusual `csi0` parent originates from a fixed clock defined in the main MT2712 file.

## Integration Points
This driver hands top-level parents to imaging consumers, especially camera sensor and image-subsystem clients. Its presence is necessary for camera-related blocks to obtain gated clocks while still reusing the centralized top-level mux tree.

## Risks
Mixing `mm_sel` and `csi0` parents means not all failures will trace back to the same upstream branch. Because the implementation is otherwise thin, most bugs here will come from incorrect gate metadata rather than control logic.

## Test/Build Signals
The expected signals are clean provider registration and successful downstream clock lookup by camera/image clients. A missing `csi0` parent or no-setclr polarity issue would be a likely root cause if only sensor-facing paths fail.
