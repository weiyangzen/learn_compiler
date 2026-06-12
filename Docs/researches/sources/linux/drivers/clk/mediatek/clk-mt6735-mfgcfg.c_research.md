# Research: sources/linux/drivers/clk/mediatek/clk-mt6735-mfgcfg.c

## Purpose
This file provides the MT6735 GPU manufacturing-clock domain together with a simple reset bank. It is the leaf provider for the `bg3d` gate used by the graphics block.

## Important APIs/Data Structures
The important structures are `mfgcfg_cg_regs`, `mfgcfg_gates[]`, `mfgcfg_rst_ofs`, `mfgcfg_resets`, and `mfgcfg_clks`. The single gate uses `mtk_clk_gate_ops_setclr` and takes `mfg_sel` as its parent.

## Control Flow
Probe is descriptor-driven through `mtk_clk_simple_probe()` matched on `mediatek,mt6735-mfgcfg`. The common helper registers the single gate and the reset bank described in `mfgcfg_clks`; removal is delegated to the common simple-remove path.

## Dependencies
It depends on the shared MediaTek gate and reset helpers, the MT6735 GPU clock/reset dt-bindings, and the top-level `mfg_sel` parent from `clk-mt6735-topckgen.c`.

## Integration Points
This node serves both clock and reset needs for GPU consumers. The small size makes it a direct leaf off the MT6735 top clock tree rather than an independent topology root.

## Risks
A single metadata mistake disables the whole domain because there is only one functional gate and one reset bank. The simplicity also means there is little local instrumentation beyond what the common helpers provide.

## Test/Build Signals
Useful signals are successful onecell clock publication and correct reset-controller exposure. GPU consumer probe failures on MT6735 would naturally lead here after verifying the upstream `mfg_sel` source.
