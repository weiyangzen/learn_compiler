# Research: sources/linux/drivers/clk/mediatek/clk-mt2712-mfg.c

## Purpose
This file is the MT2712 GPU manufacturing-clock provider. It exposes the single `mfg_bg3d` gate that enables the graphics core domain.

## Important APIs/Data Structures
The implementation centers on `mfg_cg_regs`, `mfg_clks[]`, and `mfg_desc`. The gate uses the standard `mtk_clk_gate_ops_setclr` behavior with `mfg_sel` as its parent.

## Control Flow
The `mediatek,mt2712-mfgcfg` compatible selects `mfg_desc`, and `mtk_clk_simple_probe()` registers the onecell provider with one functional gate. Removal is entirely handled by the shared simple-remove path.

## Dependencies
It depends on the MediaTek gate helper layer, MT2712 clock IDs, and the `mfg_sel` top-level mux defined in the main MT2712 clock driver.

## Integration Points
This is a thin leaf hanging off the MT2712 main clock tree. GPU consumers acquire this gate as their domain-local enable while the true rate/parent selection remains centralized in the top clock driver.

## Risks
The main risk is not algorithmic but topological: if `mfg_sel` or the shared gate metadata is wrong, the whole GPU domain fails. The minimal size also means there is no redundancy or fallback within the file.

## Test/Build Signals
Build validation is simple, and runtime validation is whether GPU drivers can resolve and enable `mfg_bg3d`. Failures usually point to parent resolution or gate polarity, not to complex control flow.
