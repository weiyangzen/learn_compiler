# Research: sources/linux/drivers/clk/mediatek/clk-mt6735-vdecsys.c

## Purpose
This driver provides the MT6735 video decoder clock and reset domain. It publishes the VDEC core gate, a separate SMI LARB1 gate, and reset mappings for both banks.

## Important APIs/Data Structures
Key structures are `vdec_cg_regs`, `smi_larb1_cg_regs`, `vdecsys_gates[]`, `vdecsys_rst_bank_ofs`, `vdecsys_rst_idx_map`, `vdecsys_resets`, and `vdecsys_clks`. Both gates use `mtk_clk_gate_ops_setclr_inv`.

## Control Flow
Probe is entirely descriptor-driven through `mtk_clk_simple_probe()` and the `mediatek,mt6735-vdecsys` OF match. The common helper registers both clocks and the two-bank reset controller described by `vdecsys_clks`.

## Dependencies
The file depends on the shared MediaTek gate/reset infrastructure, MT6735 VDEC dt-bindings, and the `vdec_sel` parent from the top clock tree.

## Integration Points
This node sits between the top-level decoder source selection and the actual decoder/LARB consumers. It also acts as the reset provider for those blocks, so video-decoder drivers integrate with both services from the same node.

## Risks
The dual-bank reset mapping introduces more room for wrong index-map entries than a one-bank leaf driver. Inverted gate semantics and reset coupling mean failures can manifest as either clock stalls or blocks held in reset.

## Test/Build Signals
The main signals are successful onecell clock and reset registration and healthy decoder consumer probes. If only the SMI path or only the core path fails, the separate gate/reset bank definitions are worth checking first.
