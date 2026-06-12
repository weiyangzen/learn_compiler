# Research: sources/linux/drivers/clk/mediatek/clk-mt6765-mm.c

## Purpose
This file implements the MT6765 multimedia subsystem gate domain. It exposes a broad set of MDP, display, DSI, SMI, camera-link, and image-download related gates under one MM block.

## Important APIs/Data Structures
Important local structures are `mm_cg_regs`, `mm_clks[]`, and `mm_desc`. Most gates use `mm_ck` as the parent, with one notable exception: `mm_hrtwt` uses `f_f26m_ck`.

## Control Flow
The driver is a standard OF-matched leaf that relies on `mtk_clk_simple_probe()` for registration via the `mediatek,mt6765-mmsys` compatible. Removal goes through the common helper.

## Dependencies
It depends on the shared gate layer, MT6765 multimedia dt-bindings, and factor clocks provided by the MT6765 main driver, especially `mm_ck` and `f_f26m_ck`.

## Integration Points
This domain is central to display and multimedia client bring-up on MT6765. It turns the top-level multimedia parent choice into the individual local enables needed by MDP, display, and cross-domain glue blocks.

## Risks
The gate table is large enough that a wrong bit or ID can affect only one multimedia slice and be hard to spot. The mixture of `mm_ck` and `f_f26m_ck` parents also means not every failure shares the same upstream source.

## Test/Build Signals
Useful signals are successful provider registration and healthy probe behavior in display/MDP consumers. If only one functional block fails, this file’s gate metadata is often a more likely culprit than the shared top clock tree.
