# Research: sources/linux/drivers/clk/mediatek/clk-mt6795-vdecsys.c

## Purpose
This file registers the MT6795 video decoder subsystem clocks. It is a small gate-only provider for the decoder engine clock and its MM larb companion clock.

## Important APIs and data structures
- `struct mtk_gate_regs vdec0_cg_regs` and `vdec1_cg_regs` describe the two decoder gate register banks.
- `struct mtk_gate vdec_clks[]` exports `vdec_cken` and `vdec_larb_cken`.
- `struct mtk_clk_desc vdec_desc` packages the gates for the generic simple-probe path.
- The binding compatible is `mediatek,mt6795-vdecsys`.

## Control flow
The platform driver uses `mtk_clk_simple_probe()` and `mtk_clk_simple_remove()` directly. At probe time the common helper reads `vdec_desc`, registers the two gates, and publishes the provider.

## Dependencies
This file depends on the MediaTek common gate helpers, Linux platform-driver APIs, and the MT6795 clock binding header. It also depends on upstream parent clocks `vdec_sel` and `mm_sel`.

## Integration points
The exported clocks are consumed by the MT6795 VDEC hardware driver and by memory-interconnect paths that need the larb gate. Parent clock names tie this leaf node back to topckgen and MM providers.

## Risks
Even though the file is small, it uses `setclr_inv` operations and two different register banks; describing the wrong bank would selectively break either the engine or larb path. Since there are only two clocks, downstream users may fail hard if either one is absent.

## Test and build signals
Signals include successful compilation, successful simple-probe registration, and downstream VDEC consumers resolving both `vdec_cken` and `vdec_larb_cken`. Decoder initialization is the practical runtime check.
