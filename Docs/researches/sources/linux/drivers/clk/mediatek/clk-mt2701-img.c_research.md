# Research: sources/linux/drivers/clk/mediatek/clk-mt2701-img.c

## Purpose
This driver provides the MT2701 IMGSYS clock domain. It publishes gates for the image SMI path, resizer, JPEG decoder path, and image-assisted video encoder clocks.

## Important APIs/Data Structures
The subsystem is described by `img_cg_regs`, `img_clks[]`, and `img_desc`. Gates use `mtk_clk_gate_ops_setclr`, matching a normal set/clear/status register arrangement.

## Control Flow
Probe is simple: the `mediatek,mt2701-imgsys` compatible selects `img_desc`, then `mtk_clk_simple_probe()` registers the onecell provider and all gates. Removal follows the standard `mtk_clk_simple_remove()` path.

## Dependencies
The file depends on the generic MediaTek gate helper, MT2701 image clock IDs, and `mm_sel` from the main MT2701 clock tree as the dominant parent. It also references consumer-specific names like `img_jpgdec` and `img_venc`.

## Integration Points
This clock domain sits between MT2701 multimedia top clocks and imaging/video consumers. The gates are likely acquired by camera, JPEG, and encoder-related drivers through DT clock phandles.

## Risks
Most gates share the same parent, so parent misconfiguration can collapse the entire domain. The table is small but spans multiple media functions, which can make it ambiguous whether a later consumer problem is in imaging, JPEG, or encoder integration.

## Test/Build Signals
Build success mainly checks dt-bindings and shared helpers. Runtime signals are clean registration and successful acquisition of the image gates by downstream JPEG or camera pipeline drivers.
