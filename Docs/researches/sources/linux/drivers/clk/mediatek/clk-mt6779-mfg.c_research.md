# Research: sources/linux/drivers/clk/mediatek/clk-mt6779-mfg.c

## Purpose
This file provides the MT6779 GPU manufacturing-clock leaf domain. It exports a single gate, `mfg_bg3d`, for the graphics block.

## Important APIs/Data Structures
The subsystem is described by `mfg_cg_regs`, `mfg_clks[]`, and `mfg_desc`. The gate uses `mtk_clk_gate_ops_setclr` and takes `mfg_sel` as its parent.

## Control Flow
Probe is fully descriptor-based through the `mediatek,mt6779-mfgcfg` OF match and `mtk_clk_simple_probe()`. Removal uses `mtk_clk_simple_remove()`.

## Dependencies
It depends on the shared gate helper and MT6779 dt-bindings, plus the upstream `mfg_sel` parent from the main MT6779 clock topology.

## Integration Points
This is the GPU-facing leaf under the MT6779 top clock tree. GPU consumers use it as the last enable point after the higher-level manufacturing parent has been chosen.

## Risks
The domain is small and therefore brittle: one wrong gate definition disables the whole graphics block. There is little local logic, so debugging focuses on metadata and upstream parent resolution.

## Test/Build Signals
The main signals are successful provider registration and clean GPU consumer acquisition of `mfg_bg3d`. Failures generally implicate this file or the shared `mfg_sel` top-parent path.
