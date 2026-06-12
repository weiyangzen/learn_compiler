# Research: sources/linux/drivers/clk/mediatek/clk-mt6797-venc.c

## Purpose
This file supplies the MT6797 video encoder subsystem clocks. It is a compact gate-only provider for four encoder-domain outputs.

## Important APIs and data structures
- `struct mtk_gate_regs venc_cg_regs` describes the single encoder gate register bank.
- `struct mtk_gate venc_clks[]` defines `venc_0` through `venc_3`.
- `struct mtk_clk_desc venc_desc` packages the gate list.
- The compatible string is `mediatek,mt6797-vencsys`.

## Control flow
Probe and remove are handled entirely by `mtk_clk_simple_probe()` and `mtk_clk_simple_remove()`. The common helper registers the four gates from the descriptor and publishes the provider.

## Dependencies
The file depends on the common MediaTek gate helpers, Linux platform-driver infrastructure, and the MT6797 clock binding header. Parents are `mm_sel` for the first gate and `venc_sel` for the others.

## Integration points
This provider is consumed by the MT6797 encode pipeline and ties into the root clock tree through `mm_sel` and `venc_sel`. The mixed-parent usage means it depends on both the top clock generator and MM domain being configured coherently.

## Risks
The gate naming is generic (`venc_0`..`venc_3`) rather than descriptive, which increases the maintenance burden because semantic meaning is external to this file. A parent mismatch on `venc_sel` will knock out three of the four gates at once.

## Test and build signals
Build success and simple-probe registration are baseline checks. Runtime evidence comes from encoder clients resolving all four gate names and from encode/JPEG-like workloads starting without clock lookup failures.
