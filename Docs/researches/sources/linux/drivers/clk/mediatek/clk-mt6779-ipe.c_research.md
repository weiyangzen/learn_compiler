# Research: sources/linux/drivers/clk/mediatek/clk-mt6779-ipe.c

## Purpose
This file implements the MT6779 image processing engine (IPE) gate domain. It exposes gates for larbs, SMI subcom, and several dedicated image-processing engines including FD, FE, RSC, and DPE.

## Important APIs/Data Structures
The important structures are `ipe_cg_regs`, `ipe_clks[]`, and `ipe_desc`. All gates use `mtk_clk_gate_ops_setclr` and share the `ipe_sel` parent.

## Control Flow
The driver is a standard leaf provider using `mtk_clk_simple_probe()` with the `mediatek,mt6779-ipesys` compatible. Removal follows the shared remove helper path.

## Dependencies
It depends on the MediaTek gate helper layer, MT6779 IPE dt-bindings, and the upstream `ipe_sel` mux from the main MT6779 clock tree.

## Integration Points
It is the local enable provider for MT6779 image-processing-engine clients. The driver converts one top-level IPE source into several gateable hardware blocks used by image-processing pipelines.

## Risks
All gates sharing one parent simplifies the topology but also means a parent misconfiguration can masquerade as a total IPE failure. The gate table is small enough that most local bugs will be simple metadata mistakes.

## Test/Build Signals
Signals are successful provider publication and correct acquisition by IPE clients. If only IPE consumers fail while other image consumers succeed, this leaf domain becomes the obvious next target.
