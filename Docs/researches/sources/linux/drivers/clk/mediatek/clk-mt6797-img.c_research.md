# Research: sources/linux/drivers/clk/mediatek/clk-mt6797-img.c

## Purpose
This file is the MT6797 image subsystem clock driver. It exports the minimal gate set needed for FDVT, DPE, DIP, and LARB6 inside the image block.

## Important APIs and data structures
- `struct mtk_gate_regs img_cg_regs` defines the image gate register layout.
- `struct mtk_gate img_clks[]` registers four image-domain clocks.
- `struct mtk_clk_desc img_desc` wraps the gate table for generic registration.
- The OF compatible is `mediatek,mt6797-imgsys`.

## Control flow
The driver uses `mtk_clk_simple_probe()` and `mtk_clk_simple_remove()` with no local probe logic. The descriptor from the match table is enough for the common helper to register the gates and publish the provider.

## Dependencies
It depends on the MediaTek common gate framework, the MT6797 clock dt-binding header, and Linux platform-driver support. The actual gates depend on an upstream `mm_sel` parent clock.

## Integration points
Image-processing drivers consume the exported clocks, while the parent contract ties the block back to the MT6797 root/top clock tree. The LARB6 gate also links the image block to system memory-interconnect usage.

## Risks
The block is simple, but leaf failures may only appear when image clients start, not at probe time. Because all four gates share the same parent domain, a top-level MM clock problem can surface here as a misleading image-subsystem failure.

## Test and build signals
Build success against the MT6797 clock bindings and successful simple-probe registration are baseline signals. Runtime validation comes from image subsystem consumers acquiring `img_fdvt`, `img_dpe`, `img_dip`, and `img_larb6`.
